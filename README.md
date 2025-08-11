# ChartVision

AI-powered dashboard analysis platform with 6 specialized agents for surgical dashboard precision.

## Overview

ChartVision analyzes existing dashboards from Power BI, Tableau, and other platforms, providing:
- Automated dashboard conversion to React components
- Visual intelligence and pattern recognition
- Component extraction and optimization
- Real-time streaming analysis via WebSocket

## Features

### 🤖 6 Specialized AI Agents
1. **Visual Parser Agent** - Extracts visual elements and layouts
2. **Data Schema Agent** - Analyzes underlying data structures
3. **Component Generator** - Creates React/Vue components
4. **Style Optimizer** - Ensures consistent design systems
5. **Interaction Mapper** - Preserves dashboard interactivity
6. **Performance Tuner** - Optimizes for web delivery

### 🚀 Core Capabilities
- **Multi-Platform Support**
  - Power BI to React conversion
  - Tableau dashboard analysis
  - Custom component generation
  - Superset integration

- **Real-time Analysis**
  - WebSocket streaming
  - Live preview updates
  - Progressive enhancement

- **Enterprise Ready**
  - REST API endpoints
  - Authentication & authorization
  - Edge function deployment
  - Scalable architecture

## Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/chartvision.git
cd chartvision

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env

# Start development server
npm run dev
```

## API Documentation

### REST Endpoints

#### Analyze Dashboard
```http
POST /api/analyze
Content-Type: application/json

{
  "dashboardUrl": "https://...",
  "platform": "powerbi|tableau|superset",
  "outputFormat": "react|vue|json"
}
```

#### Get Analysis Status
```http
GET /api/analysis/{analysisId}
```

#### Export Components
```http
GET /api/export/{analysisId}
```

### WebSocket Events

Connect to `ws://localhost:5173/ws` for real-time updates:

```javascript
const ws = new WebSocket('ws://localhost:5173/ws');

ws.on('analysis:progress', (data) => {
  console.log(`Progress: ${data.percentage}%`);
});

ws.on('component:generated', (component) => {
  console.log('New component:', component);
});
```

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Dashboard     │────▶│   ChartVision   │────▶│    React/Vue    │
│   (Source)      │     │   AI Agents     │     │   Components    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
         │                       │                         │
         │                       │                         │
         ▼                       ▼                         ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Power BI      │     │   Analysis      │     │   Optimized     │
│   Tableau       │     │   Engine        │     │   Output        │
│   Superset      │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Integration

### With Neural DataBank
ChartVision is part of the Neural DataBank ecosystem:

```javascript
import { ChartVision } from '@neural-databank/chartvision';

const analyzer = new ChartVision({
  apiKey: process.env.CHARTVISION_API_KEY,
  endpoint: 'https://api.neural-databank.com/chartvision'
});

const result = await analyzer.analyze({
  dashboardUrl: 'https://...',
  options: {
    preserveInteractions: true,
    optimizePerformance: true
  }
});
```

### With Supabase
```javascript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(url, key);

// Store analysis results
const { data, error } = await supabase
  .from('dashboard_analyses')
  .insert({
    source_url: dashboardUrl,
    analysis_result: result,
    components: generatedComponents
  });
```

## Development

### Prerequisites
- Node.js 18+
- npm or yarn
- Git

### Project Structure
```
chartvision/
├── src/
│   ├── agents/         # AI agent implementations
│   ├── api/           # REST API endpoints
│   ├── components/    # React components
│   ├── lib/          # Core libraries
│   └── utils/        # Utilities
├── docs/             # Documentation
├── tests/            # Test suites
└── examples/         # Usage examples
```

### Testing
```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

## Deployment

### Vercel
```bash
vercel deploy
```

### Docker
```bash
docker build -t chartvision .
docker run -p 5173:5173 chartvision
```

### Supabase Edge Functions
```bash
supabase functions deploy chartvision-analyze
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE) for details.

## Support

- 📧 Email: support@neural-databank.com
- 💬 Discord: [Join our community](https://discord.gg/neural-databank)
- 📚 Docs: [https://docs.neural-databank.com/chartvision](https://docs.neural-databank.com/chartvision)

---

Built with ❤️ by TBWA Neural DataBank Team