# Next.js Selectable Words Website

A modern, interactive website built with Next.js 16, featuring selectable words in the top-right corner with single and multi-select functionality.

## Features

- 🎯 **Interactive Word Selection**: Click words to select them
- 🖱️ **Multi-Select Support**: Hold `Ctrl` (Windows/Linux) or `Cmd` (Mac) to select multiple words
- 🎨 **Modern Design**: Clean, responsive UI with Tailwind CSS
- ⚡ **Fast Performance**: Built with Next.js 16 App Router
- 📱 **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- ♿ **Accessible**: Keyboard-friendly with proper ARIA attributes
- 🤖 **AI-Powered Variable Extraction**: Describe your project and let AI extract cost variables automatically
- 🌙 **Dark Mode**: Sleek dark theme throughout the entire application

## Project Features

### 📊 Production Cost Calculator
Compare costs between physical location shooting and virtual production with a comprehensive calculator that includes:
- Real-time cost calculations
- Support for 10+ variables (costs, time, quality factors, risk, environmental impact)
- Visual comparison of location vs virtual production costs
- Detailed variable definitions and explanations

### 🤖 AI Production Assistant
AI-powered chatbot that:
- Connects to local Ollama instance
- Extracts production variables from natural language descriptions
- **Uses real market data**: Includes current virtual production studio rental costs from Norway/Europe (2025)
- **Calculates realistic C_V estimates**: LED volume pricing (15k-90k NOK/day), technician rates, equipment costs
- **Estimates time savings (T_V)**: Based on typical 30-50% efficiency gains with virtual production
- Provides detailed cost breakdowns and reasoning
- Automatically populates the calculator with extracted values
- Supports multiple AI models (llama2, llama3, mistral, etc.)

### Virtual Production Cost Reference Data Included:
The AI has access to current market rates including:
- **LED Volumes**: Small (15-25k NOK/day), Medium (35-50k), Large (60-90k)
- **Studio Rental**: 5-15k NOK/day
- **Technical Crew**: 3-5k NOK/day per person (2-4 needed)
- **Equipment**: Tracking systems (5-10k), Workstations (3-5k)
- **Time Efficiency**: 30-50% faster than location shooting
- **Risk Factors**: Virtual (3-8%) vs Location (10-20%)

### How AI Extraction Works
1. Navigate to the **AI** tab
2. Describe your production project in natural language
3. AI analyzes your description and extracts all formula variables
4. Review the extracted values and AI's reasoning
5. Click "Use in Calculator" to automatically populate the calculator with these values

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Runtime**: React 19
- **AI Integration**: Ollama (local LLM)

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, or pnpm
- **Ollama** (for AI features) - [Download here](https://ollama.ai)

### Installation

1. The project is already initialized in this directory

2. Install dependencies (if needed):
```bash
npm install
```

3. **Set up Ollama (for AI assistant)**:
```bash
# Install Ollama from https://ollama.ai

# Start Ollama service
ollama serve

# Pull a model (in a new terminal)
ollama pull llama2
# or try other models: llama3, mistral, codellama, etc.
```

4. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the result.

## Usage

### Selecting Words

- **Single Select**: Click on any word to select it. Click again to deselect.
- **Multi-Select**: Hold `Ctrl` (Windows/Linux) or `Cmd` (Mac) and click on multiple words
- **Switch Selection**: Click a word without holding `Ctrl/Cmd` to deselect all others and select only that word

### Customizing Words

Edit the `words` array in `app/page.tsx`:

```typescript
const words = ['Design', 'Technology', 'Innovation', 'Creative', 'Modern', 'Digital'];
```

Replace with your own words to customize the selectable options.

## Project Structure

```
├── app/
│   ├── ai/
│   │   └── page.tsx                # AI chatbot page
│   ├── calculator/
│   │   └── page.tsx                # Production calculator page
│   ├── components/
│   │   ├── SelectableWords.tsx     # Selectable words component
│   │   └── ContentDisplay.tsx      # Dynamic content display
│   ├── page.tsx                    # Main page
│   ├── layout.tsx                  # Root layout
│   └── globals.css                 # Global styles
├── lib/
│   ├── calculations.ts             # Calculation logic and formulas
│   └── ollama.ts                   # Ollama API integration
├── public/                         # Static assets
├── tailwind.config.ts              # Tailwind configuration
├── tsconfig.json                   # TypeScript configuration
└── package.json                    # Project dependencies
```

## Components

### SelectableWords

The main component for rendering and managing selectable words.

**Props:**
- `words`: Array of strings to display
- `onSelectionChange`: Callback function triggered when selection changes

**Features:**
- Single and multi-select modes
- Visual feedback for selected state
- Smooth transitions and hover effects

### ContentDisplay

Displays dynamic content based on selected words.

**Props:**
- `selectedWords`: Array of currently selected words

## Customization

### Changing Colors

The theme uses blue/indigo by default. To change colors, edit the Tailwind classes in:
- `app/components/SelectableWords.tsx` - Change `bg-blue-600`, `border-blue-600`, etc.
- `app/components/ContentDisplay.tsx` - Modify gradient and badge colors
- `app/page.tsx` - Update header and card styling

### Adding Custom Content

Modify `app/components/ContentDisplay.tsx` to show different content based on selections.

## Building for Production

```bash
npm run build
npm start
```

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme).

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.
