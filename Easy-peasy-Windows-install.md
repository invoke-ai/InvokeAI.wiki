Special thanks to [@Procyon4778](https://github.com/Procyon4778) for acting as my (long-suffering) test subject.

## Install

1. Make sure to update your NVIDIA drivers. If you're *not* using NVIDIA's
   driver (i.e. you're using a driver package supplied by the maker of your
   graphics card/laptop/desktop), I HIGHLY suggest that you do. Start [here][].
1. Install [latest Python 3.10][] for Windows
   1. Click through "Latest Python 3 Release - Python 3.x.x"
   1. Scroll to the bottom and click "Windows installer (64-bit)" to download the actual installer
   1. Run the installer
       1. **Be sure to select "Add Python 3.x to PATH"!!!**  
       1. Either
          1. Select "Install Now"  
          or
          1. Optional, to reduce install size
             1. Select "Customize installation" and DE-select everything EXCEPT 'pip' to reduce install size
             1. Be sure that "Create shortcuts..." and "Add Python..." are selected
             1. Run the install
       1. Select "Disable path length limit"

1. Install [Git for Windows][]  
This is on a [separate page][], as it would make this page ridiculously long otherwise
1. Install [Windows Terminal][][1]
1. Install [Powershell 7][] with defaults (get the 'x64' version)
1. Open Windows Terminal (you *should* be in a Powershell 7 session by default)
1. Run the following
    1. `pip install pew`
    1. `git clone https://github.com/invoke-ai/InvokeAI.git`  
        You can do this in whichever directory you want; I have a directory called "Source"
        in my home dir for projects like this
    1. `cd InvokeAI`
    1. Save the following to a file called 'requirements.txt', in the InvokeAI directory

    ```pip
       --prefer-binary
       
       albumentations
       einops
       huggingface-hub
       imageio-ffmpeg
       imageio
       kornia
       # pip will resolve the version which matches torch
       numpy
       omegaconf
       opencv-python
       pillow
       pip>=22
       pudb
       pytorch-lightning
       scikit-image>=0.19
       streamlit
       # "CompVis/taming-transformers" IS NOT INSTALLABLE
       # This is a drop-in replacement
       taming-transformers-rom1504
       test-tube
       torch-fidelity
       torchmetrics
       transformers==4.21.*
       flask==2.1.3
       flask_socketio==5.3.0
       flask_cors==3.0.10
       dependency_injector==4.40.0
       eventlet
       git+https://github.com/openai/CLIP.git@main#egg=clip
       git+https://github.com/Birch-san/k-diffusion.git@mps#egg=k-diffusion
       git+https://github.com/lstein/GFPGAN@fix-dark-cast-images#egg=gfpgan

       # Get hardware-appropriate torch/torchvision 
       --extra-index-url https://download.pytorch.org/whl/cu116 --trusted-host https://download.pytorch.org
       torch
       torchvision
       -e .
    ```
    1.  Now run `pew new --python 3.10 -r requirements.txt invoke-ai`  

        This step creates a Python "virtual environment" and installs the
        necessary Python libraries for stable-diffusion

    At this point, you should be in the Python virtual environment (you should
    see a message similar to "Launching subshell in virtual environment. Type
    'exit' to return.")

    1. `python scripts/preload_models.py`  
        NOTE: You really only need to do this once unless something goes **badly** wrong
    1. Follow [#8 from the main Windows install instructions][] ("Now you need to install
       the weights for the big stable diffusion model") to download and
       place the SD model. Note that "linking" **is** possible on Windows, but
       it's much easier to simply move or copy the whole model into the
       'stable-diffusion' directory
1. All done! Get to prompting!  
    `& "C:\Program Files\Git\usr\bin\winpty.exe" python scripts\dream.py`  
    (`winpty` makes the prompt history work properly under Windows)
1. When you want to start a new session from scratch, open Powershell, `cd` to
   wherever the 'stable-diffusion' directory is, run `pew workon stable-diffusion`,
   then run `& "C:\Program Files\Git\usr\bin\winpty.exe" python scripts\dream.py`. Easy-peasy!

## Maintenance

1. Updating to a new release/syncing to "main" branch between releases  
    - `cd` to wherever the 'stable-diffusion' directory is
    - Run `git pull`
1. When Stability.ai releases model updates, simply download the new one and
   overwrite the existing one

[1] command.com/cmd.exe/"Command Prompt"/Powershell are "shells" - text-based programs which
    accept input and produce output. Windows Terminal and the old default
    "Windows Console Host" (which was completely invisible to users) are
    "terminals" - GUI programs which **host** shells. The equivalents outside of
    Windows, generally speaking, are bash/zsh/csh/ksh/etc. (shells) and a
    million different terminals: xterm/konsole/iterm/kitty/etc. etc. etc.

[here]: https://www.nvidia.com/Download/index.aspx
[latest Python 3.10]: https://www.python.org/downloads/windows
[Git for Windows]: https://gitforwindows.org
[separate page]: https://github.com/lstein/stable-diffusion/wiki/Install-Git-for-Windows
[Windows Terminal]: https://aka.ms/terminal
[Powershell 7]: https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.2#msi
[#8 from the main Windows install instructions]: https://github.com/invoke-ai/InvokeAI/blob/main/docs/installation/INSTALL_WINDOWS.md
