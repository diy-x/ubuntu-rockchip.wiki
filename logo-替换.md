更新
```
sudo update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/holomotion/holomotion.plymouth 150
sudo update-alternatives --set default.plymouth /usr/share/plymouth/themes/holomotion/holomotion.plymouth
```
最终步骤
```
sudo update-initramfs -u
```