# qemu H8/300について

H8/300 CPUに対応したqemuです。
エミュレートできるボードは以下のものです
* KaneBebe
* EDOSK2674R

ハードウエアサポートはまだ不完全です
動いているのは
* CPU内蔵タイマユニット(8bit / 16bit / TPU) - 内部クロックカウントだけ
* SCI
* NIC (NE2000 / SMC91C96)
だけです

## ビルド方法

`configure --target-list=h8300-softmmu`

です

その他のオプションは適宜指定してください

## 実行方法
`qemu-system-h8300 -M <kanebebe|edosk2674> -bios <ROMイメージ> `

もしくは

`qemu-system-h8300 -M <kanebebe|edosk2674> -kernel <zImage> -dtb <dtb> -append <kernel parameter>`

です

ネットワークを使いたい場合は適宜-nic / -netdevなど指定してください

## その他
qemu公式にマージする予定はありません

