The code was cloned from the NXP Git repository, branch lf_v2025.04. Why did I choose this branch? Since we obtain Yocto from NXP, and the .bb file uses this branch as the U-Boot source code, I would like to keep it consistent with the Yocto project.

In this project, I aim to conduct in-depth research on U-Boot from scratch using a new board, rather than just performing builds with minor changes. When you purchase a development board, you typically obtain complete solutions from the vendor, requiring only rebuilding and running without substantial additional work.

I have a development board named "正点原子" with an NXP i.MX6ULL CPU, which I purchased through the "咸鱼" app. The vendor (正点原子) provides a complete solution, including U-Boot source code, toolchain, and the entire BSP. However, the source code version is too old - it's from approximately 2016, which was about ten years ago, and it doesn't support the fastboot function. If you flash the device using 'mfgtool', it takes more time and requires burning the entire image.

<img width="911" height="536" alt="imx6ull" src="https://github.com/user-attachments/assets/dc782ea5-3375-4141-9d2c-98661df26e9e" />
