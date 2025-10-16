# LM Studio Integration with UI-TARS Desktop

This branch (`lm-studio-integration`) adds native support for LM Studio local models in UI-TARS Desktop.

## Features Added

- ✅ **LM Studio Provider** - Native support for LM Studio local models
- ✅ **OpenAI Compatible API** - Works with any OpenAI-compatible endpoint
- ✅ **Optional API Keys** - LM Studio typically doesn't require API keys
- ✅ **Vision Model Support** - Compatible with multimodal models like LLaVA
- ✅ **V1.5 System Prompts** - Uses advanced prompts optimized for vision tasks

## Setup Instructions

### 1. Start LM Studio
1. Download and install [LM Studio](https://lmstudio.ai)
2. Load a **vision-capable model** (e.g., LLaVA variants, Qwen-VL, etc.)
3. Go to **"Local Server"** tab
4. Start the server (default: `http://127.0.0.1:1234/v1`)
5. Note your model name from the LM Studio interface

### 2. Configure UI-TARS Desktop
1. Launch UI-TARS Desktop (run `pnpm run dev:ui-tars`)
2. Go to **Settings** → **VLM Settings**
3. Configure the following:
   - **VLM Provider**: Select "LM Studio (Local Models)"
   - **VLM Base URL**: `http://127.0.0.1:1234/v1`
   - **VLM API Key**: Leave empty (not required for LM Studio)
   - **VLM Model Name**: Your model name (e.g., `qwen/qwen3-vl-4b`)
   - **Use Responses API**: Leave disabled

### 3. Test the Setup
1. Choose **Local Computer Operator** or **Local Browser Operator**
2. Enter an instruction like: "Take a screenshot and tell me what you see"
3. The AI should process the screen and provide intelligent responses

## Supported Models

### Recommended Vision Models for LM Studio:
- **LLaVA variants** (llava-v1.6-mistral-7b, llava-v1.6-34b)
- **Qwen-VL models** (qwen2-vl-7b, qwen2-vl-2b)
- **Phi-3 Vision** (phi-3-vision-128k-instruct)
- **Any multimodal model** that supports vision + text

### Model Requirements:
- ✅ **Vision support** (can process images)
- ✅ **Instruction following** capability
- ✅ **JSON output** support (preferred but not required)

## Configuration Examples

### Basic LM Studio Setup
```yaml
VLM Provider: "LM Studio (Local Models)"
VLM Base URL: "http://127.0.0.1:1234/v1" 
VLM API Key: "" # Leave empty
VLM Model Name: "microsoft/Phi-3-vision-128k-instruct"
```

### Ollama Setup (using OpenAI Compatible)
```yaml
VLM Provider: "OpenAI Compatible API"
VLM Base URL: "http://127.0.0.1:11434/v1"
VLM API Key: "" # Leave empty  
VLM Model Name: "llava:7b"
```

### Custom Vision API Setup
```yaml
VLM Provider: "OpenAI Compatible API"
VLM Base URL: "http://your-server:port/v1"
VLM API Key: "your-api-key-if-required"
VLM Model Name: "your-vision-model"
```

## Advanced Configuration

### System Prompt Customization
The integration automatically uses V1.5 system prompts which work well with vision models. These prompts are optimized for:
- Computer control actions
- Screenshot analysis  
- UI element detection
- Task completion

### Performance Tuning
For optimal performance:
- Use **4-bit quantized models** for faster inference
- Ensure adequate **GPU memory** (8GB+ recommended)  
- Set appropriate **context length** in LM Studio
- Consider **CPU vs GPU** offloading based on your hardware

## Troubleshooting

### Common Issues

**1. "Model Not Responding"**
- Verify LM Studio server is running
- Check the Base URL is correct
- Ensure model name matches exactly

**2. "Invalid Actions"**
- Model may need better instructions
- Try different vision models
- Check if model supports tool calling

**3. "Connection Errors"**
- Confirm LM Studio port (default: 1234)
- Check firewall/network settings
- Verify API endpoint accessibility

### Debug Mode
Enable debug logging in UI-TARS to see detailed model requests/responses:
1. Open Developer Tools in the app
2. Check Console for model interaction logs
3. Verify request/response format

## Changes Made

### Code Changes
1. **Added LM Studio Provider Types**
   - `VLMProviderV2.lm_studio`
   - `VLMProviderV2.openai_compatible`

2. **Added Model Version Support**
   - `UITarsModelVersion.LM_STUDIO`
   - `UITarsModelVersion.OPENAI_COMPATIBLE`

3. **Updated Validation**
   - Optional API keys for LM Studio
   - Provider-specific form validation

4. **Enhanced System Prompts**
   - LM Studio uses V1.5 prompts
   - Optimized for vision tasks

### Files Modified
- `apps/ui-tars/src/main/store/types.ts` - Added provider enums
- `apps/ui-tars/src/main/utils/agent.ts` - Added model version mapping
- `packages/ui-tars/shared/src/constants/vlm.ts` - Added model versions
- `apps/ui-tars/src/main/store/validate.ts` - Updated validation
- `apps/ui-tars/src/renderer/src/components/Settings/category/vlm.tsx` - Form updates

## Testing

### Manual Testing Steps
1. Set up LM Studio with a vision model
2. Configure UI-TARS Desktop settings
3. Run computer control tasks:
   - Simple screenshot analysis
   - UI element interaction  
   - Multi-step tasks
   - Error handling scenarios

### Expected Behavior
- ✅ Takes screenshots automatically
- ✅ Analyzes UI elements intelligently
- ✅ Generates appropriate actions (click, type, scroll)
- ✅ Handles task completion gracefully
- ✅ Provides meaningful feedback

## Contributing

To extend this integration:

1. **Add new providers** in `VLMProviderV2` enum
2. **Create custom system prompts** for specific model types
3. **Enhance validation logic** for provider-specific requirements
4. **Add provider-specific optimizations** in model configuration

## Branch Information

- **Branch**: `lm-studio-integration`
- **Base**: `main`
- **Status**: Ready for testing
- **Next Steps**: Testing, refinement, and potential merge to main

## Support

For issues or questions:
1. Check LM Studio logs for model-specific issues
2. Review UI-TARS Desktop console for connection problems
3. Verify model compatibility with vision tasks
4. Test with different models if issues persist