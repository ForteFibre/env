# env
- setup.bashを実行するだけで環境構築ができる魔法のスクリプト
- 途中で止めると予期せぬエラーが起こる可能性があるので絶対に途中で止めないでください

## 対応OS
- Ubuntu 24.04 / 26.04
- ROS 2 のディストリビューションは OS に合わせて自動で選ばれます。CUDA / cuDNN / TensorRT は共通です（[group_vars/all.yaml](group_vars/all.yaml)）

| Ubuntu | ROS 2   | CUDA | cuDNN | TensorRT |
| ------ | ------- | ---- | ----- | -------- |
| 24.04  | jazzy   | 13.5 | 9.29  | 11.5     |
| 26.04  | lyrical | 13.5 | 9.29  | 11.5     |

- 変えたい場合は [amd64.env](amd64.env) の該当行のコメントを外して上書きしてください
- CUDA 13 は Turing（RTX 20 系）より前の GPU をサポートしていません
