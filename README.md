# fprintd-gaokun-config

高锟3（华为 MateBook E Go，sc8280xp）的 fprintd 配置，让 fprintd 能访问
Goodix GDIX5125 指纹传感器 `/dev/gaokun3_fpcmd`。

## 作用

安装一个 systemd drop-in：
`/etc/systemd/system/fprintd.service.d/10-gaokun.conf`

```ini
[Service]
Environment=FP_GAOKUN3_FPCMD=/dev/gaokun3_fpcmd
DeviceAllow=/dev/gaokun3_fpcmd rw
DeviceAllow=/dev/gpiochip4 rw
```

`libfprint-gaokun` 把传感器注册为虚拟 libfprint 设备，只有设置
`FP_GAOKUN3_FPCMD` 后才会发现它；`DeviceAllow` 让 fprintd 的 systemd
沙箱放行指纹设备和 GPIO。

本包不修改 fprintd 源码，也不修改 PAM；PAM 是可选的手动步骤，见下面的
“PAM 集成”。

## 与默认配置的区别

发行版自带的 `fprintd.service` 不会设置 `FP_GAOKUN3_FPCMD`，也不会放行
`/dev/gaokun3_fpcmd` 和 `/dev/gpiochip4`。因此即使已经安装了
`libfprint-gaokun`，不装这个 drop-in 时 fprintd 仍然找不到高锟3 的指纹
设备。

本配置只做设备发现和访问授权，不改变指纹匹配算法、超时或 PAM 策略，也
不会自动启用指纹登录。

## 下载 DEB 并安装

适用于 Debian/Ubuntu 等使用 `dpkg`/`apt` 的发行版。

- 下载地址：
  <https://artifacts.chyk.ink/aosc/pool/main/f/fprintd-gaokun-config/fprintd-gaokun-config_1-0_all.deb>
- 依赖：`fprintd (>= 1.94.5)`、`libfprint-gaokun (>= 1.94.10)`
- SHA256：
  `3adcbe54231df5e5ebe5986edbb571d4b9bdf436e048dc1cd5d85782ec16057f`

```sh
curl -fLO https://artifacts.chyk.ink/aosc/pool/main/f/fprintd-gaokun-config/fprintd-gaokun-config_1-0_all.deb
sudo apt-get install ./fprintd-gaokun-config_1-0_all.deb
```

也可以直接用 `dpkg`：

```sh
sudo dpkg -i fprintd-gaokun-config_1-0_all.deb
sudo apt-get -f install
```

安装后让 systemd 重新加载并重启 fprintd：

```sh
sudo systemctl daemon-reload
sudo systemctl restart fprintd
systemctl status fprintd
```

之后可以用 `fprintd-enroll` 和 `fprintd-verify` 验证指纹设备是否可用。

卸载：

```sh
sudo apt-get purge fprintd-gaokun-config
```

`/etc/systemd/system/fprintd.service.d/10-gaokun.conf` 由 dpkg 作为
conffile 管理，升级时保留本地修改；purge 会删除该文件。

## 手动安装

不是每个发行版都用 `.deb`。直接把仓库里的 `10-gaokun.conf` 放到
systemd 的 drop-in 目录即可。

```sh
sudo install -Dm644 10-gaokun.conf \
    /etc/systemd/system/fprintd.service.d/10-gaokun.conf
sudo systemctl daemon-reload
sudo systemctl restart fprintd
```

前提是已经安装带 `gaokun3_fpcmd` 驱动的 libfprint 1.94.10 构建
（例如 `libfprint-gaokun`），否则 fprintd 没有对应驱动。

检查配置是否生效：

```sh
systemctl show fprintd -p Environment
systemctl show fprintd -p DeviceAllow
```

应能看到 `FP_GAOKUN3_FPCMD=/dev/gaokun3_fpcmd`，以及两个设备节点的放行
规则。

## Desktop 内核迁移与 GPIO 编号

更新后的 libfprint-gaokun 会在初始化前显式选择 Goodix GDIX5125，因此不再依赖内核默认选择传感器。旧版 libfprint 在 gaokun3/linux 的兼容性补丁仍存在时也可以继续使用。

默认 GPIO 路径仍然是 `/dev/gpiochip4`。新版 libfprint 支持环境变量 `FP_GAOKUN3_GPIOCHIP`，如果更换内核后编号变化，先用 `gpioinfo` 或 `gpiodetect` 确认控制器 label 为 `f100000.pinctrl` 且有 230 条线，再通过 `sudo systemctl edit fprintd` 添加本地 drop-in。例如确认设备为 gpiochip5 后：

```ini
[Service]
Environment=FP_GAOKUN3_GPIOCHIP=/dev/gpiochip5
DeviceAllow=/dev/gpiochip5 rw
```

执行 `sudo systemctl daemon-reload` 后重启 fprintd。不要为解决编号变化而跳过驱动的控制器身份校验，也不需要放行所有 GPIO 设备。现有编号未变化时不用修改配置。

## PAM 集成

见 `PAM.md`。默认不启用指纹登录；确认 `fprintd-enroll` / `fprintd-verify`
可用后再修改 PAM，并保留一个 root shell 以防被锁在系统外。

## 文件

- `10-gaokun.conf`：安装到
  `/etc/systemd/system/fprintd.service.d/10-gaokun.conf`
- `PAM.md`：PAM 手动集成说明，安装到
  `/usr/share/doc/fprintd-gaokun-config/PAM.md`

## 相关仓库

- libfprint 源码与高锟驱动：
  <https://github.com/gaokun3/libfprint-gaokun>
