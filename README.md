# Switching-Machine
A machine that switches between courses of action.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Switch to the other task, machine!" \
  | uvx switching-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install switching-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
switching-machine -a multilogue.txt
```
Or:
```bash
switching-machine multilogue.txt > response.txt
```
Or:
```bash
switching-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import switching_machine
```
