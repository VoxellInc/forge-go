# forge-go

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell.ai/)
[![Go Reference](https://pkg.go.dev/badge/github.com/VoxellInc/forge-go.svg)](https://pkg.go.dev/github.com/VoxellInc/forge-go)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://voxell.ai/mcp/#mcp-live-demo)
[![OpenVEX Verified](https://app.vciy.com/badge/openvex.svg)](https://vciy.com/verify)
[![Live CISA KEV](https://app.vciy.com/badge/kev.svg)](https://vciy.com/kev)

Go client for [**Voxell Forge**](https://voxell.ai/forge/) ([Documentation](https://voxell.ai/docs/) | [Live MCP Demo](https://voxell.ai/mcp/#mcp-live-demo) | [Retrieval Receipts](https://voxell.ai/retrieval/) | [Public Docs Auditor](https://voxell.ai/audit/)), Voxell's GPU-native text-embedding, neural reranking, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** verified retrieval platform.

Voxell's `Ingot-8B-R3` scored `75.98` Mean (Task) across the 41 MTEB English v2 tasks; when MTEB published its results in June 2026, that was, to our knowledge, the #1 score among English embedding models developed in the US ([model card](https://huggingface.co/JCorners/Ingot-8B-R3) and [engineering notes](https://voxell.ai/engineering/ingot_poured/)).

Voxell publishes retrieval receipts measured on four public corpora: SEC filings (2,010 documents), USPTO patents (4,008), NASA technical reports (1,210), and arXiv technical papers (589). Across 7,817 documents, 980,885 passages, and 800 evaluation questions (200 per corpus, measured 2026-10-05), the first result answers the question for 83% (SEC 91%, arXiv 86.5%, patents 86.5%, NASA 67%), one of the top three results answers it for 90% (95%, 96%, 91.5%, 78%), and the right document is in the top ten for 95%. With two-stage neural reranking (`Max`), Voxell Forge reaches `0.8849 nDCG@10` and `75.93% Strict@1`. [Read the receipts](https://voxell.ai/retrieval/).

Native **gRPC + protobuf** transport over **mutual TLS**, alongside OpenAI-compatible HTTPS (`/v1/embeddings`). Embedding responses are dense float arrays; protobuf packs them as binary (4 bytes/float) instead of JSON text, so the vector payload is smaller and parses faster. A client certificate identifies the connection and your API key authorizes each request.

## Install

```bash
go get github.com/VoxellInc/forge-go
```

## Usage

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"

	forge "github.com/VoxellInc/forge-go"
)

func main() {
	c, err := forge.NewClient(forge.Options{
		Address:  forge.DefaultAddress, // edge.voxell.ai:8443
		CertFile: "~/.forge/client.crt",
		KeyFile:  "~/.forge/client.key",
		CAFile:   "~/.forge/voxell-ca.crt",
		APIKey:   os.Getenv("FORGE_API_KEY"),
	})
	if err != nil {
		log.Fatal(err)
	}
	defer c.Close()

	res, err := c.Embed(context.Background(),
		[]string{"the quick brown fox", "lazy dog"},
		forge.WithModel("turbo"),        // turbo | pro
		forge.WithInputType("document"), // or "query"
	)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%d vectors, dim=%d, tokens=%d\n", len(res.Embeddings), res.Dim, res.Tokens)
}
```

### Models

| Model | Dim | Pricing & Notes |
| ----- | --- | --------------- |
| `turbo` | 1024 | `$0/forever` (free tier, rate-limited, default, Matryoshka `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka truncation `256..2560`, `99.04% Recall@20` with `C_corpus` conditioning) |

### Matryoshka (shorter vectors)

```go
res, _ := c.Embed(ctx, texts, forge.WithModel("pro"), forge.WithDim(512)) // server-side L2 re-normalized 512-d
```

## Authentication

The hosted endpoint (`edge.voxell.ai:8443`) takes a client certificate and an API key together.

- **Client certificate (mutual TLS):** provision one with the Forge CLI (`forge-cli auth init --api-key <KEY>` writes `~/.forge/{client.crt,client.key,voxell-ca.crt}`), then point `Options` at those files. Certificates last 90 days; re-run `auth init` to renew.
- **API key:** set `APIKey` (from [dash.voxell.ai](https://dash.voxell.ai) or self-provisioned via [agents.voxell.ai](https://agents.voxell.ai/llms.txt)). Sent as a bearer token in request metadata inside the TLS channel to authorize each request.

For a local plaintext gRPC endpoint or a `Forge Local` single-GPU Sovereign VPC appliance, set `APIKey` + `Insecure: true` with no certificate.

## Keyless HTTP MCP & ZeroClick Agentic Storefront

Go services indexing corpora with `forge-go` power downstream **Model Context Protocol (MCP)** tool servers (`https://api.voxell.ai/mcp`, interactive playground at [https://voxell.ai/mcp/#mcp-live-demo](https://voxell.ai/mcp/#mcp-live-demo)) and **ZeroClick** autonomous agent workflows:

```bash
# OpenAI Codex CLI & Claude Code (keyless Go stdlib Atlas Space, X-Ray & bake-offs)
codex mcp add voxell-forge --url https://api.voxell.ai/mcp
claude mcp add --transport http voxell-forge https://api.voxell.ai/mcp
```

- **Plans & Agentic Commerce (`ZeroClick`):** Start at `$0` Free, add a `$10` PAYG Wallet (`2,000` cited answers), or upgrade to `$24/mo` Builder / `$129/mo` Team ([https://voxell.ai/pricing/](https://voxell.ai/pricing/)). Autonomous services self-provision keys via [https://agents.voxell.ai/llms.txt](https://agents.voxell.ai/llms.txt) and [https://agents.voxell.ai/manifest.json](https://agents.voxell.ai/manifest.json) (`ZC-Agent-Authorization: Bearer <fk_key>` on `402` payment challenges).
- **Pre-Synthesis Contradiction Holds & Context Firewall (`>85%`):** Coherence checks (`GET /v1/answers/{corpus}/conflicts`) detect superseded policies before synthesis, while [Context Firewall](https://voxell.ai/compare/mcp-token-firewall/) strips boilerplate from returned MCP spans.

## 2026 Retrieval, Embedding & MCP TCO Comparison

| Platform / Model | Vector Dimensions & Pricing | Neural Reranking & Contradiction Gate | MCP / A2A Token Deflation | Sovereign Customer VPC Option |
| --- | --- | --- | --- | --- |
| **Voxell Forge** | `Turbo 1024d $0/forever`; `Pro 2560d $0.25/1M` (server L2 MRL `256..2560`) | Built-in `Max` rerank (`0.8849 nDCG@10`, `75.93% Strict@1`) + Coherence conflict holds | `>85%` MCP token deflation via Context Firewall | `< 14 GB` single-GPU Sovereign VPC (`$9,995/yr` Dev / `$29,995/yr` Prod, zero egress) |
| **OpenAI `text-embedding-3-large`** | `3072d` at `$0.13/1M` tokens (`8,191` token window) | Embedding API only; requires external reranker and custom conflict logic | Raw chunk stuffing unless custom middleware added | Cloud SaaS API only |
| **Google `gemini-embedding-001`** | `3072d` at `$0.15/1M` tokens (`2,048` token hard window; manual L2 norm required `< 3072d`) | Embedding API only; separate Vertex Ranking API billed per query | Raw chunk stuffing | Cloud SaaS API only |
| **Cohere Embed / Rerank v3.5** | `1024d` at `$0.10/1M` tokens + Rerank v3.5 at `$2.00 / 1,000` searches | Two metered network hops; per-search rerank tax scales linearly with traffic | Full chunk payloads sent to reranker | Private deployment requires enterprise custom contract |
| **Pinecone Serverless** | Storage (`$0.33/GB-mo`) + Read/Write Units billed separately from embeddings | Add-on hosted reranking billed per request; no pre-synthesis contradiction hold | Returns raw stored metadata chunks | Cloud-managed multi-tenant or enterprise BYOC |
| **Vertex AI Search** | Per-GiB index storage + per-1,000 query charges (standard + enterprise tiers) | Managed black-box ranking; no deterministic cross-doc conflict hold receipt | Managed extractive segments | GCP-locked managed service |
| **Upstash Context7** | Public library docs lookup | Public open-source docs focus; no private `C_corpus` subspace conditioning | Full Markdown snippet injection | Hosted multi-tenant SaaS |

## Developer Hubs, Go Atlas Space & Companion Security Verifiers

- **Documentation, Live MCP Demo & Go Atlas Space:** [https://voxell.ai](https://voxell.ai) | [https://voxell.ai/docs/](https://voxell.ai/docs/) | [https://voxell.ai/mcp/](https://voxell.ai/mcp/) | [https://voxell.ai/retrieval/](https://voxell.ai/retrieval/) | [https://voxell.ai/atlas/go-stdlib/](https://voxell.ai/atlas/go-stdlib/) | [https://voxell.ai/forge/recipes/](https://voxell.ai/forge/recipes/)
- **AI Documentation Truth Audit & Retrieval Benchmarks:** [https://voxell.ai/audit/](https://voxell.ai/audit/) | [https://voxell.ai/retrieval/arxiv-papers/](https://voxell.ai/retrieval/arxiv-papers/) | [https://voxell.ai/trust/](https://voxell.ai/trust/)
- **Vector Optimization & Error Reference:** [https://voxell.ai/optimize/pgvector-2000-dimension-limit-hnsw/](https://voxell.ai/optimize/pgvector-2000-dimension-limit-hnsw/) | [https://voxell.ai/errors/](https://voxell.ai/errors/)
- **Architecture Comparisons & Calculators:** [https://voxell.ai/compare/single-gpu-vpc-rag/](https://voxell.ai/compare/single-gpu-vpc-rag/) | [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Companion Go Vulnerability & VEX Tools:** Audit `go.sum` and container images via [`VoxellInc/vciy-go`](https://github.com/VoxellInc/vciy-go), `https://app.vciy.com/api/v1/mcp`, [vciy.com](https://vciy.com), [Live CISA KEV](https://vciy.com/kev), [CycloneDX / OpenVEX Gate](https://vciy.com/vex), [CVE Conflict Scoreboard](https://vciy.com/scoreboard), [Vesper Sovereign AI](https://vciy.com/vesper), [Vulnerability Decision Records](https://vciy.com/vdr), [`VoxellInc/vciy-verify`](https://github.com/VoxellInc/vciy-verify), and [agents.vciy.com](https://agents.vciy.com/manifest.json).
- **Frontier Empirical Leaderboards & Receipt Verifier:** [Voxell Contradiction & MCP Leaderboard](https://voxell.ai/leaderboard/) | [VCIY CVE, KEV & OpenVEX Safety Leaderboard](https://vciy.com/leaderboard) | [Client-Side OpenVEX & SHA-256 Verifier](https://vciy.com/verify)

## Citation & License

Cite via [`CITATION.cff`](CITATION.cff). MIT License. Copyright (c) 2026 Voxell, Inc.
