# Main 
Main parameters for generating frames of video.
## Prompt table
You can use prompts to guide the generation process for each outpaint step. For example, 
| **outpaint step**  | **prompt** |
| ------------- | ------------- |
| 0 | Jungle with lush green trees and clear blue sky |
|  3 | Jungle with tall brown trees and orange sunset sky |
|  5 | Jungle with sparse trees and dark stormy sky  |
|  10 | Jungle with yellow autumn trees and purple twilight sky |

assuming `Total Outpaint Steps = 14`

Outpaint step of 0 to 3 uses "Jungle with lush green trees and clear blue sky"
Outpaint step of 3 to 5 uses "Jungle with tall brown trees and orange sunset sky"
Outpaint step of 5 to 10 uses "Jungle with sparse trees and dark stormy sky "
Outpaint step of 10 to 14 uses "Jungle with yellow autumn trees and purple twilight sky"
<!-- TODO: Prompts, Negative prompt, Total Outpaint Steps, Guidance Scale, sampling steps for each outpaint, custom initial image -->

# Video

<!-- Frame per second, Zoom mode, number of start frame dupe, number of last frame dupe, Zoom Speed -->

# Outpaint

<!-- TODO: Denoising Strength, Mask Blur, Masked content, Inpaint Full Resolution, masked padding -->