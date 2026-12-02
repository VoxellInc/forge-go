# forge-go

Go client for [**Voxell Forge**](https://voxell.ai/forge/), Voxell's GPU-native text-embedding and retrieval platform.

Voxell's Ingot-8B-R3 ranks #1 for English on the public MTEB leaderboard (English v2), with a 75.98
mean task score across 41 tasks. See the [model card](https://huggingface.co/JCorners/Ingot-8B-R3)
and [Voxell Forge](https://voxell.ai/forge/).

Voxell also publishes retrieval receipts measured on four public corpora: SEC filings (2,010
documents), USPTO patents (4,008), NASA technical reports (1,210), and arXiv technical papers (589).
That is 7,817 documents and 980,885 passages, with 200 questions per corpus, measured 2026-10-05.
Across the 800 questions the first result answers the question for 83% (SEC 91%, arXiv 86.5%,
patents 86.5%, NASA 67%), one of the top three results answers it for 90% (95%, 96%, 91.5%, 78%),
and the right document is in the top ten for 95%. With two-stage neural reranking (`Max`), Voxell
Forge reaches `0.8849 nDCG@10` and `75.93% Strict@1`.
[Read the receipts](https://voxell.ai/retrieval/).

Native **gRPC + protobuf** transport over **mutual TLS**, not HTTP/JSON. Embedding responses
are dense float arrays; protobuf packs them as binary (4 bytes/float) instead of JSON text, so the
vector payload is smaller and parses faster. A client certificate identifies the connection and
your API key authorizes each request.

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
| `turbo` | 1024 | `$0` forever (free tier, rate-limited, default, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka truncation `256..2560`) |

### Matryoshka (shorter vectors)

```go
res, _ := c.Embed(ctx, texts, forge.WithModel("pro"), forge.WithDim(512)) // re-normalized 512-d
```

## Authentication

The hosted endpoint (`edge.voxell.ai:8443`) takes a client certificate and an API key together.

- **Client certificate (mutual TLS):** provision one with the Forge CLI
  (`forge-cli auth init --api-key <KEY>` writes `~/.forge/{client.crt,client.key,voxell-ca.crt}`),
  then point `Options` at those files. It identifies the connection. Certificates last 90 days;
  re-run `auth init` to renew.
- **API key:** set `APIKey`. It is sent as a bearer token in request metadata, inside the TLS
  channel, and authorizes each request.

For a local plaintext gRPC endpoint (or `Forge Local` sovereign VPC appliance), set `APIKey` + `Insecure: true` and no certificate.

## Documentation, Benchmarks & Zero-Install MCP

- **Voxell Forge Overview:** [https://voxell.ai/forge/](https://voxell.ai/forge/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`VoxellInc/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **Migrate from OpenAI `text-embedding-3-large`:** [https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/)
- **Vertex AI Search vs Forge Sovereign VPC:** [https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/](https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/)

## License

MIT (c) Voxell, Inc.
