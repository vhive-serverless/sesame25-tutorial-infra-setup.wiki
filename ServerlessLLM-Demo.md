# Setup
We will demonstrate the demo in a vscode terminal(the server is only reachable through vscode tunnel). By the time the demo starts, I should have already prepared everything, but in case there is any disconnection/issue with the server, I will still record the procedure of setting up here step by step:

  0. Frist, use `nvidia-smi` to check if there is any process running on GPUs, if there is, clean all redudant processes first. Then, use `ray stop` to stop any hanging ray cluster.
  1. Start ray head node:
```
conda activate sllm
ray start --head --port=6379 --num-cpus=4 --num-gpus=0 \
--resources='{"control_node": 1}' --block
```
  2. Open a new terminal
```
conda activate sllm-worker
ray start --address=0.0.0.0:6379 --num-cpus=4 --num-gpus=4 \
--resources='{"worker_node": 1, "worker_id_0": 1}' --block
```
  3. Open a new terminal
```
conda activate sllm-worker
sllm-store start
```
4. Open a new terminal
```
cd ~/proj/prometheus
./pushgateway
```
5. Open a new terminal
```
cd ~/proj/prometheus
./prometheus --config.file=prometheus.yml
```
After the above steps, setup is done, there should be 5 active terminals after setup, Ruiqi will start them in advance using tmux, you can check if there are 5 active tmux sessions.

# Demo
On the demo, we will run the following commands on Ruiqi's laptop's vscode terminal, all steps in the setup should be done before the demo starts. If not, please contact him asap.
1. On a new vscode terminal, type the following commands:
```
conda activate sllm
sllm-serve start --pushgateway_url localhost:9091
```
The expected output would be:
```
INFO:     Started server process [2850785]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8343 (Press CTRL+C to quit)
(SllmController pid=2850887, ip=129.215.164.142) INFO 02-27 07:50:28 controller.py:66] Starting scheduler
(SllmController pid=2850887) INFO 02-27 07:50:23 controller.py:57] Starting store manager
(FcfsScheduler pid=2851056, ip=129.215.164.142) INFO 02-27 07:50:29 fcfs_scheduler.py:54] Starting FCFS scheduler
(FcfsScheduler pid=2851056, ip=129.215.164.142) INFO 02-27 07:50:29 fcfs_scheduler.py:111] Starting control loop
```
2. Open another terminal
```
conda activate sllm
sllm-cli deploy --model meta-llama/Meta-Llama-3-8B
```
Expected output:
```
INFO 02-27 08:03:39 deploy.py:160] Deploying model Qwen/Qwen2.5-7B-Instruct.
INFO 02-27 08:06:33 deploy.py:170] Model registered successfully.
```
3. Now, in the same terminal, open a chatbox application
```
cd ~/proj/demo/
conda activate demo
python chatbot.py
```
This will open a chatbot application, you can type in prompt and get response from ServerlessLLM(This would typically take ~30s)
![image](https://github.com/user-attachments/assets/cfc524ce-5d8c-4ef4-8de1-ce66d3e71cea)
(Notice that response might not be very meaningful, llama3-8B is not a very stable model, just explain to the student that we use a small model and the accuracy is not very high if they ask)
4. On chrome, login to https://lrq619.grafana.net/dashboards
It should be a window always opened there, if you encounter any problem, please contact Ruiqi asap
You should be able to see two curves:
![image](https://github.com/user-attachments/assets/e05605cd-ee1f-4ded-9ec6-9932d8e454ce)
With the yellow curve denoting the number of GPU, green curve denoting request arrival rate(request/minute)
5. Finally, on the vscode tunnel, start to send multiple requests at a very fast speed
```
cd ~/proj/demo/
conda activate demo
python chatbot.py
```
On the input, type `cmd:send_requests`, the script will start to send 100 requests to ServerlessLLM and the two curves will show something like this:
![image](https://github.com/user-attachments/assets/6b8ff3b7-0319-44f9-868a-d116c1d81f52)

# Clean up
Can just keep it running, or if you want, can also ctrl+c on the terminal you started the `sllm-serve start --pushgateway_url localhost:9091` command