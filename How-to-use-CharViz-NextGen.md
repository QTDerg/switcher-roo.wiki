`This guide assumes the user has basic computer skills and familiarity with file management.`

Requirements:
- NVIDIA GTX 1060 6GB or better graphics card (AMD or Intel not supported)

Setup Instructions:
1. Download and install A1111 stable-diffusion-webui from: https://github.com/AUTOMATIC1111/stable-diffusion-webui

2. Locate and edit the "webui-user.bat" file.

3. Add the following arguments to COMMANDLINE_ARGS:
   --opt-sdp-no-mem-attention --api --listen --cors-allow-origins=*

   The line should look like this:
   `set COMMANDLINE_ARGS= --opt-sdp-no-mem-attention --api --listen --cors-allow-origins=*`

4. Download PDXL V6 from https://civitai.com/models/257749/pony-diffusion-v6-xl and place it in the "models/Stable-diffusion" folder.

5. Open the webui and load the PDXL V6 model.

CharViz NextGen should now be functional. Remember to set the resolution by clicking the "Set res" button.

`Recommended model may change in the future.`

**Note:** Custom Sliders 1 & 2 currently function as Muscularity and Body Fat % sliders. Make sure to enable them in App Settings & Customization -> Sliders (in Create custom stuff section)

To run on your phone:
1. (On PC) Download and unzip nginx http://nginx.org/download/nginx-1.25.2.zip
2. Put the website into html folder and launch nginx.exe
3. On your phone in the browser type the PC's LAN IP (e.g. 192.168.0.69)
4. Enable CharViz NextGen and type the last **digit** of PC LAN IP (e.g. 69) into the text box above "LAN" button.
5. Tap "LAN" button.