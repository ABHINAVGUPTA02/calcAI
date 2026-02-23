# calcAI

A small calculator powered by OpenAI's API using **tool/function calling**. You ask in natural language (e.g. "what is 2+2?") and the model chooses and calls the right arithmetic tool (add, subtract, multiply, divide).

## Usage

1. Open `main.ipynb` in Jupyter or VS Code.
2. Run all cells in order (they load env, define tools, and start the client).
3. Set `user_prompt` to your question, e.g. `"what is 2+2?"` or `"multiply 3 and 7"`.
4. Run the cell that calls `loop(messages)`.

The assistant will only perform basic arithmetic; other requests are rejected as out of scope.

## Tools

The model can call these functions:

- **add**(a, b)  
- **subtract**(a, b)  
- **multiply**(a, b)  
- **divide**(a, b)  

Tool schemas are sent to the API; the same names are used in the notebook to look up and execute the real Python functions when the model requests a tool call.
