Special thanks to [@Procyon4778](https://github.com/Procyon4778) for acting as my (long-suffering) test subject.

## Install

1. Install [latest Python 3.10][] for Windows
1. Install [Git for Windows][]
1. Open Powershell/cmd.exe  
(I highly recommend (the new-ish) [Windows Terminal][][^1])
1. Run the following
    1. `pip install pew`
    1. `git clone https://github.com/lstein/stable-diffusion.git`  
        You can do this in whichever directory you want; I have a directory called "Source"
        in my home dir for projects like this
    1. `cd stable-diffusion`
    1. `pew new --python 3.10 -r requirements.txt ldm_py310`  
        (the name ("ldm_py310") can be anything you want - I try to name
        venvs so it's **really** obvious what they're for)

        This step creates a Python "virtual environment", and installs the
        Python libraries which stable-diffusion needs into it

        Use the following for 'requirements.txt'

        ```python
        albumentations==0.4.3
        einops==0.3.0
        huggingface-hub==0.8.1
        imageio-ffmpeg==0.4.2
        imageio==2.9.0
        kornia==0.6.0
        numpy==1.22
        omegaconf==2.1.1
        opencv-python==4.6.0.66
        pillow==9.2.0
        pudb==2019.2
        pytorch-lightning==1.4.2
        streamlit==1.12.0
        taming-transformers-rom1504==0.0.6
        test-tube>=0.7.5
        torch-fidelity==0.3.0
        torchmetrics==0.6.0
        torchvision==0.12.0
        transformers==4.19.2
        git+https://github.com/openai/CLIP.git@main#egg=clip
        git+https://github.com/lstein/k-diffusion.git@master#egg=k-diffusion
        torch@https://download.pytorch.org/whl/cu113/torch-1.11.0%2Bcu113-cp310-cp310-win_amd64.whl
        -e .
        ```

    1. `python scripts/preload_models.py`  
        NOTE: You really only need to do this once unless something goes **badly** wrong
    1. Follow [#8 from the main Windows install instructions][] to download and
       place the SD model. Note that "linking" **is** possible on Windows, but
       it's much easier to simply move or copy the whole model into the
       'stable-diffusion' directory
1. All done! Get to prompting!  
    `winpty python scripts\dream.py`  
    (`winpty` makes the prompt history work properly under Windows)
1. When you want to start a new session from scratch, open Powershell/cmd.exe, `cd` to
   wherever the 'stable-diffusion' directory is, run `pew workon ldm_py310`,
   then run `winpty python scripts\dream.py`. Easy-peasy!

## Maintenance

1. Updating to a new release/syncing to "main" branch between releases  
    - `cd` to wherever the 'stable-diffusion' directory is
    - Run `git pull`
1. When Stability.ai releases model updates, simply download the new one and
   overwrite the existing one

[^1]: command.com/cmd.exe/Powershell are "shells" - text-based programs which
    accept input and produce output. Windows Terminal and the old default
    "Windows Console Host" (which was completely invisible to users) are
    "terminals" - GUI programs which **host** shells. The equivalents outside of
    Windows, generally speaking, are bash/zsh/csh/ksh/etc. (shells) and a
    million different terminals: xterm/konsole/iterm/kitty/etc. etc. etc.

[latest Python 3.10]: https://www.python.org/downloads/windows
[CUDA Toolkit 11.3 x64 for Windows 10]: https://developer.nvidia.com/cuda-11.3.0-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exe_local
[Git for Windows]: https://gitforwindows.org
[Windows Terminal]: https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701
[#8 from the main Windows install instructions]: https://github.com/lstein/stable-diffusion#windows
