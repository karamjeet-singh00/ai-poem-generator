# AI Poem Generator

A sophisticated AI-powered poem generation system that creates beautiful poetry based on user-provided keywords, styles, and emotions using GPT-2 language model.

## Description

The AI Poem Generator is an innovative Natural Language Processing (NLP) application that leverages the power of Generative AI to create original poetry. Users can specify keywords, choose from various poetry styles (haiku, sonnet, free verse, etc.), and set the emotional tone of the poem. The system then generates unique, contextually relevant poems that capture the essence of the input parameters.

## Problem Statement

Traditional poetry generation systems often produce generic, repetitive, or contextually inappropriate content. Many existing solutions lack the flexibility to incorporate user preferences such as specific themes, emotional tones, and stylistic choices. There was a need for a system that could:

- Generate contextually relevant poetry based on user keywords
- Support multiple poetry styles and formats
- Incorporate emotional nuances into the generated content
- Provide a clean, easy-to-use interface for poem generation
- Produce high-quality, coherent poetic content

## Objective

The primary objective of this project is to develop an AI-powered poem generation system that:

1. **Generates High-Quality Poetry**: Create original, coherent, and aesthetically pleasing poems using advanced language models
2. **Provides Flexibility**: Support multiple poetry styles (haiku, sonnet, free verse, limerick, ballad, acrostic)
3. **Incorporates User Preferences**: Allow users to specify keywords, emotions, and stylistic preferences
4. **Ensures Quality**: Implement quality control measures to prevent repetition and maintain coherence
5. **Offers Ease of Use**: Provide a simple command-line interface for poem generation

## What is Generative AI?

Generative AI refers to artificial intelligence systems that can create new content, such as text, images, music, or code, rather than just analyzing or classifying existing data. These systems learn patterns from vast amounts of training data and use that knowledge to generate novel outputs that resemble the training data.

In the context of this project, Generative AI is used to create original poetry by:
- Learning linguistic patterns, poetic structures, and stylistic elements from training data
- Understanding context and semantic relationships between words
- Generating coherent sequences of text that follow poetic conventions
- Adapting to user-specified constraints (keywords, style, emotion)

## Model Used

This project utilizes **GPT-2 Medium**, a transformer-based language model developed by OpenAI. GPT-2 Medium is a 355M parameter variant of the GPT-2 architecture, which provides a good balance between generation quality and computational efficiency.

### Why GPT-2 Medium?

- **Proven Performance**: GPT-2 has demonstrated strong performance in text generation tasks
- **Efficient**: Medium variant offers good quality without excessive computational requirements
- **Flexible**: Can be fine-tuned and configured for specific use cases
- **Open Source**: Freely available through Hugging Face Transformers library

## How the Poem Generation Works

The poem generation process follows these steps:

1. **Input Processing**: 
   - User provides keywords (comma-separated), poetry style, and optional emotion
   - Keywords are parsed and cleaned

2. **Prompt Construction**:
   - A contextually rich prompt is created using the keywords, style, and emotion
   - The prompt includes starter lines with poetic patterns to guide generation
   - Different patterns are used based on the selected poetry style

3. **Text Generation**:
   - GPT-2 Medium model processes the prompt
   - Generation parameters are optimized for poetry:
     - Temperature: 0.9 (for creative variation)
     - Top-p: 0.85 (nucleus sampling for quality)
     - Repetition penalty: 1.4 (to avoid repetitive phrases)
     - Max length: 150 tokens (for focused content)

4. **Post-Processing**:
   - Generated text is cleaned and formatted
   - Poem lines are extracted from the model output
   - Proper line breaks and formatting are applied

5. **Output**:
   - Formatted poem is displayed in the console
   - Poem is saved to a timestamped file in the `outputs/` directory with metadata

## Tech Stack

- **Python 3.8+**: Core programming language
- **PyTorch**: Deep learning framework for model execution
- **Transformers (Hugging Face)**: Library for accessing and using GPT-2 model
- **Accelerate**: Library for optimized model inference

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- CUDA-capable GPU (optional, for faster generation)

### Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/ai-poem-generator.git
   cd ai-poem-generator
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Verify installation**:
   ```bash
   python poem_generator.py --help
   ```

## How to Run the Project

### Basic Usage

Generate a poem with default settings:
```bash
python poem_generator.py
```

### Advanced Usage

Generate a poem with custom keywords, style, and emotion:
```bash
python poem_generator.py --keywords "ocean,sunset,silence" --style "haiku" --emotion "serenity"
```

### Command-Line Arguments

- `--keywords`: Comma-separated keywords for the poem (default: "ocean,sunset,silence")
- `--style`: Poetry style - choices: free verse, haiku, sonnet, limerick, ballad, acrostic (default: "free verse")
- `--emotion`: Emotion to express in the poem (optional)
- `--output_file`: Output filename (default: "generated_poem.txt")

### Examples

**Haiku about nature:**
```bash
python poem_generator.py --keywords "mountain,clouds,wind" --style "haiku" --emotion "serenity"
```

**Sonnet about love:**
```bash
python poem_generator.py --keywords "heart,love,forever" --style "sonnet" --emotion "joy"
```

**Free verse about urban life:**
```bash
python poem_generator.py --keywords "city,lights,night" --style "free verse" --emotion "energy"
```

## Sample Output

```
=== Generated Poem ===

Ocean flows in the night,
Sunset drifts through silence,
Silence echoes with ocean.

Poem saved to outputs/generated_poem_20250612_121633.txt
```

**File Output** (`outputs/generated_poem_20250612_121633.txt`):
```
=== Generated Poem ===

Generated with:
- model: gpt2-medium
- keywords: ocean,sunset,silence
- style: haiku
- emotion: serenity

Ocean flows in the night,
Sunset drifts through silence,
Silence echoes with ocean.
```

## Project Structure

```
ai-poem-generator/
├── poem_generator.py    # Main poem generation script
├── utils.py             # Utility functions for text processing
├── settings.py          # Configuration settings for model and generation
├── requirements.txt     # Project dependencies
├── README.md           # Project documentation
├── .gitignore          # Git ignore rules
└── outputs/            # Generated poems (created automatically)
```

## Future Improvements

1. **Enhanced Model Support**: 
   - Fine-tune GPT-2 on poetry datasets for better quality
   - Support for larger models (GPT-2 Large, GPT-3, etc.)
   - Option to use different base models

2. **Improved Poetry Quality**:
   - Better rhyme detection and enforcement
   - Syllable counting for haiku and other structured forms
   - Meter detection and adherence

3. **User Interface**:
   - Web-based interface using Flask/FastAPI
   - Interactive GUI application
   - Real-time generation preview

4. **Advanced Features**:
   - Multi-language support
   - Poem editing and refinement suggestions
   - Batch generation with multiple variations
   - Poetry style transfer

5. **Performance Optimization**:
   - Model quantization for faster inference
   - Caching mechanisms for repeated queries
   - GPU optimization and batch processing

6. **Evaluation Metrics**:
   - Automatic quality scoring
   - Rhyme and meter analysis
   - Semantic coherence metrics

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Author

**Karamjeet Singh**

---

*Generated with ❤️ using GPT-2 Medium*
