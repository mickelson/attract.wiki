There is an package in the Arch User Repository that will download and compile the latest commit for you.

`$ curl -L -O https://aur.archlinux.org/packages/at/attract-git/attract-git.tar.gz`

`$ tar xvf attract-git.tar.gz`

`$ cd attract-git`

`$ makepkg -s`

`# pacman -U attract-git.xxxxxxxxxxxxxxxx.pkg.tar.xz`

Above not working in some cases.
Recent successful build (tested in Garuda) in 2022 actually looks like

`$ git clone https://aur.archlinux.org/attract-git.git`

then extract by whatever means (file located in current command line directory)

`$ cd attract-git`

`$ makepkg -s`
     
             ### The version below will change, and the file extension too. Look for the file that was created in the same folder you ran makepkg in. Or use tab in the command line to complete the filename.
`$ sudo pacman -U attract-git-2.6.1.r60-1-x86_64.pkg.tar.zst` 


