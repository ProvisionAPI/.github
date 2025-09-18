# ProvisionAPI™

**API-first server provisioning platform for 18+ cloud providers**

---

## 🚀 What We Do

ProvisionAPI™ is a Cloudflare-native platform that revolutionizes server provisioning through a unified API. We make it simple for developers to provision and manage servers across multiple cloud providers with a single, consistent interface.

### ✨ Key Features

- 🌍 **Multi-Provider Support**: 18+ providers including Hetzner, DigitalOcean, AWS, Azure, GCP, IBM Cloud, HPE GreenLake
- 💳 **Stripe-First Billing**: Usage-based metering with transparent pricing tiers
- 📋 **Template System**: Pre-configured templates for LAMP, Docker, Next.js, LLM inference
- ⚡ **Cloudflare-Native**: Built on Workers, KV, and R2 for global performance
- 🤖 **AI-Ready**: Optimized for LLM agents and chatbots with structured outputs
- 🔒 **Enterprise-Grade**: Multi-tenant architecture with secure authentication

## 🏗️ Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Client Apps   │───▶│  Cloudflare API  │───▶│  Cloud Provider │
│  CLI, Web, AI   │    │     Workers      │    │ Hetzner/DO APIs │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                       ┌────────┴────────┐
                       │  Stripe Billing  │
                       │  KV Cache + R2   │
                       └─────────────────┘
```

## 📊 Pricing

| Plan | Monthly | API Calls | Overage |
|------|---------|-----------|---------|
| Developer | $29 | 100 | $0.20 |
| Startup | $199 | 1,000 | $0.15 |
| Agency | $999 | 5,000 | $0.10 |
| Enterprise | $4,999 | 100,000 | $0.05 |

## 🌟 Repositories

### Core Platform
- **[app](https://github.com/ProvisionAPI/app)** - Main ProvisionAPI™ platform (Cloudflare Workers)

### SDKs & Tools
- **JavaScript/TypeScript SDK** - Coming soon
- **Python SDK** - Coming soon
- **Go SDK** - Coming soon
- **CLI Tool** - Coming soon

### Templates & Examples
- **Templates** - Pre-configured deployment templates
- **Examples** - Integration examples and demos

## 🤖 AI Integration

Perfect for AI agents and LLM integration:

```python
# OpenAI Function Calling Example
{
  "name": "provision_server",
  "description": "Provision a cloud server",
  "parameters": {
    "type": "object",
    "properties": {
      "provider": {"type": "string", "enum": ["hetzner", "digitalocean", "aws", "azure"]},
      "region": {"type": "string"},
      "os": {"type": "string"},
      "template_id": {"type": "string"}
    }
  }
}
```

## 🔗 Links

- **Website**: [provisionapi.com](https://provisionapi.com)
- **Documentation**: [docs.provisionapi.com](https://docs.provisionapi.com)
- **API**: [api.provisionapi.com](https://api.provisionapi.com)
- **Status**: [status.provisionapi.com](https://status.provisionapi.com)

## 📄 License

MIT License - Open source with commercial support available.

---

*Building the future of infrastructure provisioning, one API call at a time.*