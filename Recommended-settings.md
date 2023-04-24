## Recommendations

To achieve the best results, is recommended that you follow these guidelines:

1. Use an Inpainting Model: Ensure that the model you are using is specifically designed for inpainting.

2. Set Parameters: Set the following parameters in the Infinite Zoom > Outpaint tab:
   - `mask_blur` = 0
   - `Denoising Strength` = 1

3. In the Web-UI settings, select Stable Diffusion and adjust the following:
   - `Inpainting conditioning mask strength` = 1
   - `Noise multiplier for img2img` = 1
   - Uncheck `Apply color correction to img2img results to match original colors.`
   - `Clip skip` = 1

By following these recommendations, you can improve the quality of your Intinite zoom videos and achieve better results.
