# Troubleshooting

There's many features in the bot, so there's plenty of opportunity for a screw or two to come loose.

## Stable Diffusion model won't change after using /imgmodel :
 - Models will only load if A1111 has already calculated a hash (they must be loaded manually at least once in A1111).
 - Ensure that you are using the correct model name.  You can fetch your model list by [visiting this link](http://127.0.0.1:7860/sdapi/v1/sd-models) (update with your address/port if different)
 - Ensure that the value in **dict_imgmodels.yaml** is wrapped in double quotes. Example:`sd_model_checkpoint: "sdxl\\RealitiesEdgeXL_4.safetensors [f61328e842]"`