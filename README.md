# Customer Service Based on a ReAct Agent

This project implements an autonomous AI agent based on the ReAct paradigm, primarily designed for intelligent customer support and question answering in e-commerce scenarios.


## Architecture
![架构图](https://muyu001.oss-cn-beijing.aliyuncs.com/img/2024-09-19-1024.png)


## Steps

1. **Set up a virtual environment**
   - Create a dedicated virtual environment:
   
     ```bash
     conda create --name react_ai_agent python==3.11
     ```

   - Activate the environment:

     ```bash
     conda activate --name react_ai_agent
     ```

2. **Install project dependencies**
   - Navigate to the project directory and install the required packages with `pip`:

     ```bash
     pip install -r requirements.txt
     ```

3. **Update the configuration**
   - If you are using the OpenAI API, create a new `.env` file with the following content:

     ```bash
     API_KEY="xxxxx"
     ```

   - If you are using an open-source model hosted with Ollama, make sure the Ollama RESTful API is accessible, and set `use_model` to `true` in the `config.json` file.

4. **Run the ReAct Agent**
   ```bash
   python main.py