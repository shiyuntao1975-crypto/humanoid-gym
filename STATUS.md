# 4090 训练状态（自动推送）

- 更新时间: 2026-12-21 18:53:01

## GPU
0, NVIDIA GeForce RTX 4090, 57 %, 7776 MiB
1, NVIDIA GeForce RTX 4090, 65 %, 14549 MiB

## humanoid-gym 训练进程
3386007 timeout 6h python scripts/train.py algo=ppo_roa_risk task=G1/hdmi/push_door-hand-c30-ev task.num_envs=4096 total_frames=150000000 headless=true wandb.mode=offline hydra.run.dir=/home/robot/iros27/HDMI/outputs/s3/B3 seed=0 algo.constraint=cvar algo.cost_channel=0 algo.cost_budget=0.131424 algo.lam_max=0.1 algo.lam_lr=0.002

## 训练摘要（hg_train_v2_long.log）
                    [1m Learning iteration 9998/10000 [0m                     
                       Mean reward: 182.91
               Mean episode length: 2401.00
                   Total timesteps: 2457354240
                               ETA: 6.8s
                    [1m Learning iteration 9999/10000 [0m                     
                       Mean reward: 183.90
               Mean episode length: 2401.00
                   Total timesteps: 2457600000
                               ETA: 3.4s

## 最新 checkpoint
/home/robot/humanoid-gym/logs/XBot_ppo/Aug23_07-35-40_v2_dr/model_10000.pt
/home/robot/humanoid-gym/logs/XBot_ppo/Aug23_07-35-40_v2_long/model_10000.pt
/home/robot/humanoid-gym/logs/XBot_ppo/Aug23_07-35-40_v2_dr/model_9900.pt

## HOVER 最近产物
总计 8
drwxrwxr-x 4 robot robot 4096  8月 21 09:54 student
drwxrwxr-x 4 robot robot 4096  8月 20 12:16 teacher
