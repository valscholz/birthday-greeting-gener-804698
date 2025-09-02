# Joe Rogan-Inspired Birthday Message Agent

Users want a fast, personalized birthday message with the energetic, conversational 'podcast host' vibe popularly associated with Joe Rogan, centered on a topic they provide. They also need clear safety and attribution so the message does not impersonate or imply endorsement by the real person.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
