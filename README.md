# env
- setup.bashを実行するだけで環境構築ができる魔法のスクリプト
- 途中で止めると予期せぬエラーが起こる可能性があるので絶対に途中で止めないでください

## 対応OS
- Ubuntu 22.04 / 24.04 / 26.04
- ROS 2 のディストリビューションと CUDA / cuDNN / TensorRT のバージョンは OS に合わせて自動で選ばれます（[group_vars/all.yaml](group_vars/all.yaml)）

| Ubuntu | ROS 2   | CUDA |
| ------ | ------- | ---- |
| 22.04  | humble  | 12.4 |
| 24.04  | jazzy   | 12.4 |
| 26.04  | lyrical | 13.5 |

- 変えたい場合は [amd64.env](amd64.env) の該当行のコメントを外して上書きしてください
