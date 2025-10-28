# Vyre Exanimus GPT SDK

[![PyPI version](https://badge.fury.io/py/vyre-exanimus-gpt.svg)](https://badge.fury.io/py/vyre-exanimus-gpt)
[![Python Versions](https://img.shields.io/pypi/pyversions/vyre-exanimus-gpt)](https://pypi.org/project/vyre-exanimus-gpt/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Official Python SDK for Vyre Exanimus GPT API - The most advanced AI platform for content generation, analysis, and automation.

## Features

- 🚀 **High Performance**: Optimized for speed and reliability
- 🔒 **Enterprise Security**: End-to-end encryption and compliance
- 🎯 **Multiple Models**: Access to various AI models for different tasks
- 📊 **Analytics**: Built-in usage tracking and analytics
- 🔄 **Async Support**: Full async/await support for high-throughput applications
- 🛡️ **Auto Retry**: Intelligent retry logic with exponential backoff
- 📝 **Type Hints**: Full type annotations for better IDE support

## Installation

```bash
pip install vyre-exanimus-gpt
```

## Quick Start

```python
from vyre_exanimus_gpt import VyreExanimusGPT

# Initialize the client
client = VyreExanimusGPT(api_key="your-api-key-here")

# Generate text
response = client.generate(
    prompt="Write a compelling product description for a smart fitness tracker",
    max_tokens=200,
    temperature=0.7
)

print(response.text)
```

## Authentication

The SDK automatically handles authentication using API tokens. You can obtain tokens from your dashboard at [vyreexanimus.com](https://vyreexanimus.com).

```python
# Using environment variable
import os
os.environ["VYRE_API_KEY"] = "your-api-key"

client = VyreExanimusGPT()  # Will read from environment

# Or pass directly
client = VyreExanimusGPT(api_key="your-api-key")
```

## Core Methods

### Text Generation

```python
response = client.generate(
    prompt="Create a marketing campaign for eco-friendly products",
    model="vyre-exanimus-gpt-1.2",
    max_tokens=500,
    temperature=0.8,
    top_p=0.9,
    frequency_penalty=0.0,
    presence_penalty=0.0
)

print(f"Generated: {response.text}")
print(f"Tokens used: {response.tokens_used}")
print(f"Confidence: {response.confidence}")
```

### Market Analysis

```python
insights = client.analyze_market_data({
    "industry": "wearables",
    "target_market": "fitness_enthusiasts",
    "competitors": ["Fitbit", "Garmin", "Apple"],
    "market_size": "50B",
    "growth_rate": "15%"
})

print(f"Trends: {insights.trends}")
print(f"Recommendations: {insights.recommendations}")
```

### Chatbot Creation

```python
chatbot = client.create_chatbot({
    "name": "Customer Support Bot",
    "personality": "helpful",
    "domain": "e-commerce",
    "language": "en",
    "training_data": ["customer_queries.json"]
})

print(f"Chatbot ID: {chatbot.id}")
print(f"Status: {chatbot.status}")
```

### Image Generation

```python
image = client.generate_image(
    description="A sleek smartwatch displaying fitness metrics on a person's wrist",
    style="photorealistic",
    resolution="1024x1024",
    quality="high"
)

print(f"Image URL: {image.url}")
print(f"Metadata: {image.metadata}")
```

### Translation

```python
translated = client.translate_text(
    text="Hello, how are you today?",
    target_language="es",
    source_language="en"
)

print(f"Translation: {translated}")
```

### Sentiment Analysis

```python
sentiment = client.sentiment_analysis(
    text="I love this new fitness tracker! The battery lasts forever and the heart rate monitor is incredibly accurate.",
    aspects=["features", "accuracy", "design", "battery"]
)

print(f"Sentiment: {sentiment.label}")
print(f"Confidence: {sentiment.confidence}")
print(f"Aspects: {sentiment.aspects}")
```

## Advanced Usage

### Async Operations

```python
import asyncio
from vyre_exanimus_gpt import AsyncVyreExanimusGPT

async def main():
    client = AsyncVyreExanimusGPT(api_key="your-api-key")

    # Generate multiple responses concurrently
    tasks = [
        client.generate(prompt=f"Write a blog post about {topic}")
        for topic in ["AI", "Machine Learning", "Data Science"]
    ]

    responses = await asyncio.gather(*tasks)

    for response in responses:
        print(response.text[:100] + "...")

asyncio.run(main())
```

### Batch Processing

```python
# Process multiple prompts in batch
batch_prompts = [
    "Generate social media post about AI",
    "Create email newsletter content",
    "Write product description",
    "Generate blog post outline"
]

batch_response = client.batch_generate(
    prompts=batch_prompts,
    options={
        "temperature": 0.7,
        "max_tokens": 300
    }
)

for i, result in enumerate(batch_response.results):
    print(f"Prompt {i+1}: {result.text[:50]}...")
```

### Streaming Responses

```python
# Stream long-form content
stream = client.generate_stream(
    prompt="Write a comprehensive guide about machine learning",
    max_tokens=2000
)

for chunk in stream:
    print(chunk, end="", flush=True)
```

### Custom Workflows

```python
# Create complex AI workflows
workflow = client.create_custom_workflow({
    "name": "Content Creation Pipeline",
    "steps": [
        {
            "type": "generate",
            "prompt": "Generate blog post topic ideas",
            "output_key": "topics"
        },
        {
            "type": "analyze",
            "input_key": "topics",
            "output_key": "analysis"
        },
        {
            "type": "generate",
            "prompt": "Write blog post based on analysis: {analysis}",
            "output_key": "content"
        }
    ],
    "triggers": ["manual", "scheduled"],
    "outputs": ["content", "metadata"]
})

print(f"Workflow ID: {workflow.id}")
```

## Error Handling

```python
from vyre_exanimus_gpt.exceptions import (
    AuthenticationError,
    RateLimitError,
    APIError,
    ValidationError
)

try:
    response = client.generate(prompt="Hello world")
except AuthenticationError:
    print("Invalid API key")
except RateLimitError:
    print("Rate limit exceeded, please try again later")
except ValidationError as e:
    print(f"Validation error: {e}")
except APIError as e:
    print(f"API error: {e}")
```

## Configuration

```python
from vyre_exanimus_gpt import VyreExanimusGPT

# Advanced configuration
client = VyreExanimusGPT(
    api_key="your-api-key",
    base_url="https://api.vyreexanimus.com",  # Custom endpoint
    timeout=30,  # Request timeout in seconds
    max_retries=3,  # Maximum retry attempts
    retry_delay=1.0,  # Initial retry delay
    retry_backoff=2.0,  # Exponential backoff multiplier
    headers={  # Custom headers
        "User-Agent": "MyApp/1.0",
        "X-Custom-Header": "value"
    }
)
```

## CLI Usage

The SDK includes a command-line interface for quick testing:

```bash
# Install with CLI support
pip install vyre-exanimus-gpt[cli]

# Set API key
export VYRE_API_KEY="your-api-key"

# Generate text
vyre-exanimus-gpt generate "Write a haiku about AI"

# Interactive mode
vyre-exanimus-gpt interactive

# Check usage
vyre-exanimus-gpt usage
```

## Rate Limiting

The SDK automatically handles rate limiting with intelligent backoff:

```python
# Rate limits are handled automatically
response = client.generate(prompt="Long text that might hit limits")

# Custom rate limit handling
from vyre_exanimus_gpt import RateLimiter

limiter = RateLimiter(requests_per_minute=60)
client = VyreExanimusGPT(api_key="key", rate_limiter=limiter)
```

## Logging

```python
import logging

# Enable debug logging
logging.basicConfig(level=logging.DEBUG)

# Custom logger
logger = logging.getLogger("vyre-sdk")
logger.setLevel(logging.INFO)

client = VyreExanimusGPT(api_key="key", logger=logger)
```

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- 📖 [Documentation](https://docs.vyreexanimus.com)
- 💬 [Discord Community](https://discord.gg/vyreexanimus)
- 🐛 [Issue Tracker](https://github.com/vyre-exanimus/vyre-exanimus-gpt-sdk/issues)
- 📧 [Email Support](mailto:support@vyreexanimus.com)

---

Made with ❤️ by the Vyre Exanimus Team
