# Virtual Therapy Coach AI

This early backend notebook sets up Flask and an in-memory journal list. It sends a short test greeting to an OpenAI chat model. It does not include an iOS client, a working therapy service or persistent journal storage.

## Run the notebook

1. Start Jupyter in an isolated Python environment. Provide `OPENAI_API_KEY` and `OPENAI_MODEL` through the environment before launching Jupyter. Choose a model that accepts Chat Completions requests.
2. Open `VirtualTherapyCoach_Backend.ipynb`. The first cell installs the demonstration dependencies, including the legacy OpenAI Python client.
3. Run the cells in order. The final cell makes a billable API request. Use test inputs only and clear outputs before committing.

This is an educational coding prototype. Do not use it for medical care or enter personal journal content.

## License

The original source code is licensed under the [GNU General Public License, version 3 only](LICENSE) (GPL-3.0-only). Third-party dependencies, datasets and models retain their own terms.
