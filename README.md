# Multimodal LLM Assignment

### Path 1 - Tools Pipeline
Audio -> text -> better text -> image
- Whisper for speech
- GPT2 makes better prompt  
- Stable Diffusion makes image

### Path 2 - Adapters
Image -> text description
- Uses LLaVA model
- Has vision encoder + adapters + LLM
- Good for image understanding

### Path 3 - Unified  
Image -> caption
- BLIP-2 model
- Efficient with Q-Former
- Fast and small

## How to run
Open `multimodal_assignment.ipynb` in Google Colab

Or run locally:
```bash
pip install transformers diffusers accelerate pillow openai-whisper
```

Then run each cell in the notebook

## Comparison

| Thing | Path 1 | Path 2 | Path 3 |
|-------|--------|--------|--------|
| Speed | slow | medium | fast |
| Size | big | huge | medium |
| Quality | ok | best | good |
| Easy? | yeah | need GPU | need GPU |

Path 1 = modular  
Path 2 = best quality  
Path 3 = production ready  
