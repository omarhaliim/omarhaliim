# Omar Halim

**Senior Software Engineer, Applied AI at PwC** · Cairo, Egypt

I build AI applications and backend services in **Go and Python**. I also work across the stack, from a PostgreSQL schema to the React screen or Flutter app that people use.

## A small Go problem I like

A client stops reading. A producer keeps sending. What happens to the goroutine waiting on a full channel?

```go
func send[T any](ctx context.Context, out chan<- T, value T) error {
	select {
	case out <- value:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

A bigger buffer just postpones the problem. With this helper, the caller can cancel a blocked send when the reader leaves. One subtle detail is that if both cases are ready, **either can win**. Cancellation gives the sender a way out, but it doesn’t guarantee that the last value won’t be sent.

## Selected projects

| Project | What I built |
| :--- | :--- |
| [Radio 9090](https://play.google.com/store/apps/details?id=com.zeel.radio9090&hl=en) | A Flutter app, Flask backend and React dashboard for an Egyptian radio station. The app reached **50,000+ downloads in its first three months**. |
| [Natinda API](https://github.com/omarhaliim/Natinda-Backend/blob/main/routes/api.php) | A Laravel e-commerce backend with OTP verification, payments and order management. I also built the Next.js storefront and deployed it on AWS. |
| [Operating system simulator](https://github.com/omarhaliim/operatingsystem) | An early Java project exploring how a batch operating system manages several programs at once. |

## Tools I use

| Area | Technologies |
| :--- | :--- |
| AI applications | LangGraph · LangChain · MCP · Agent2Agent (A2A) |
| Backend & APIs | Go · Python · FastAPI · gRPC · REST · GraphQL · PHP · Laravel |
| Data | PostgreSQL · Redis · MySQL · SQL |
| Cloud & delivery | Docker · Kubernetes · Azure · AWS · Jenkins |
| Web & mobile | TypeScript · React · Next.js · Flutter |

**Currently reading** · *Designing Data-Intensive Applications*, 2nd edition. I’m especially interested in what clients can safely assume when replicas fall behind.
