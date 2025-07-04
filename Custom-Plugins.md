# Introduction
Writing custom plugins has been designed to be as quick and pain-free as possible, as most of the heavy lifting is done for you. All plugins amalgam uses are located in the `plugins` directory. This is where your plugin will live. 

You shouldn't need to create any files besides your plugin, as they will be generated at runtime if necessary. All plugins around the same concept, e.g. `media` or `browser`, can be located in one Python file as Amalgam's PluginController will find each Plugin class in these modules. 

# Plugin Template
The following can be used as a template: 
```python
# This import is required for the Abstract Plugin class
from src.plugin import Plugin

# This import is required for the Text To Speech Output
from src.speech_recognition.stt_tts import Output

class MyCustomPlugin(Plugin):
    def startup():
        # Code will run when the plugin is first loaded
        pass

    def execute():
        # Code will run after startup.
        print("Hello World!")
        Output.tts("Hello User!")

    def shutdown():
        # Code will run after execution, can be used for cleanup or confirmation
        pass

    def get_identifier():
        # Returns a unique string identifier for your plugin. 
        # No two plugins can have the same identifier
        return "my_custom_plugin_id"

    def register_commands():
        # Returns a list of strings that represent the diverse voice commands
        # Amalgam will train intent recognition on these.
        return [
            "Activate my custom plugin.",
            "Run custom task.",
            "Start custom action.",
        ]

    def get_description():
        # Returns a brief, descriptive string for your plugin.
        # This description is used by AI to determine the correct plugin. 
        return "This is a custom plugin that performs a demonstration task."
```

All functions must be included; otherwise, exceptions will be thrown. For `startup()` and `shutdown()`, using the pass keyword will be sufficient if no content is required. 

# Core Functions (src)
These can be imported by including `src.[header]` e.g. `src.config`
Most core functions include docstrings to further assist plugin development. 

## Config (src.config)
The `Config` class provides static methods for interacting with Amalgam's configuration data. You will most commonly import it like this: `from src.config import Config`. All methods are static, meaning you call them directly on the class (e.g., `Config.save_data()`).

### Useful `Config` Methods for Plugins
* `Config.set_data(key: str, value: dict) -> None`
    * **Description:** Set a specific configuration value by key.
    * **Usage:** Use this to update a setting in Amalgam's configuration.
    * **Example:** `Config.set_data("deafened", True)`

* `Config.save_data(config_path: str) -> None`
    * **Description:** Save the current configuration data to a file.
    * **Usage:** Essential for persisting any changes made with `set_data`.
    * **Example:** `Config.save_data(CONFIG_FILE)` (You should  import `CONFIG_FILE` from main `from src.main import CONFIG_FILE`).

* `Config.get_data_full() -> dict`
    * **Description:** Get the full configuration data as a dictionary.
    * **Usage:** Retrieve the entire configuration.
    * **Example:** `full_config = Config.get_data_full()`

* `Config.get_data(key: str) -> dict`
    * **Description:** Get a specific configuration value by its key.
    * **Usage:** Access existing settings from Amalgam's config.
    * **Example:** `is_enabled = Config.get_data("ai_enabled")`

* `Config.get_nested_data(keys: list) -> dict`
    * **Description:** Get a specific configuration value from a nested dictionary structure using a list of keys as a path.
    * **Usage:** Access values deep within the configuration.
    * **Example:** `llm_port = Config.get_nested_data(["ai_config", "port"])`

## LLM (src.llm)
The `LLM` class provides static methods for interacting with Amalgam's LLM. You will most commonly import it like this: `from src.llm import LLM`. For reference, `lmstudio` is commonly imported `as lms`

* `LLM.construct_chat(system_dir: str, user_text: str = "") -> lms.Chat` 
	* **Description:** Creates an LM Studio chat object. It loads a **system message** from a specified file (which sets the AI's persona or initial behavior) and includes an optional **initial user message**. If the system prompt file is missing, a default one will be used. 
	* **Usage:** Initialize a new conversation with the local LLM, defining its role and providing the first user input. 
	* **Parameters:** 
		 * `system_dir` (`str`): The file path to the text file containing the system prompt. Usually this is sourced `from src.main import LLM_PROMPT_DIR`
		 *  `user_text` (`str`, optional): The initial message from the user to begin the conversation. Defaults to an empty string. 
	* **Returns:** A configured `lmstudio.Chat` object, ready for further interaction. See the [LM Studio docs](https://lmstudio.ai/docs/python/llm-prediction/working-with-chats) for more information on `lms.Chat`

* `LLM.query(query: Union[str, lms.Chat], format: Optional[Dict] = None) -> str`
    * **Description:** Sends a query to the locally hosted Large Language Model (LLM) and retrieves its response.
    * **Usage:** Get a text response from the LLM based on a given prompt or conversation history.
    * **Parameters:**
        * `query` (`Union[str, lms.Chat]`): The input for the LLM. This can be a simple string or a pre-constructed `lms.Chat` object (from `LLM.construct_chat`) containing conversation history and system prompts.
        * `format` (`Optional[Dict]`, optional): An optional dictionary specifying the desired response format (e.g., `{"type": "json_object"}`). Defaults to `None`.
    * **Returns:** The LLM's response as a string.
    * **Example:**
		```python
		# Querying with a simple string for a quick answer
		single_query_response = LLM.query("What is the capital of France?")
		print(f"Capital: {single_query_response}")
		```

* `LLM.query_with_tools(query: Union[str, lms.Chat], tools: List[Any]) -> None`
    * **Description:** Sends a query to the locally hosted Large Language Model (LLM) and enables it to utilize a provided set of tools to fulfill requests. This method is crucial for "AI Mode" where the LLM directly executes plugins.
    * **Usage:** Allow the LLM to access and call functions based on the user's query.
    * **Parameters:**
        * `query` (`Union[str, lms.Chat]`): The input for the LLM. This can be a simple string or a pre-constructed `lms.Chat` object (from `LLM.construct_chat`).
        * `tools` (`List[Any]`): A list of tool definitions that the LLM can "call" to perform actions. These tend to be a functions. See [LM Studio Docs](https://lmstudio.ai/docs/python/agent/act) for more info.
    * **Returns:** This method does not explicitly return a value (`None`). Instead, it triggers actions (e.g., plugin execution, tool execution) through the `model.act()` function based on the LLM's decision.

* `LLM.get_tools(directory: str) -> list` 
	* **Description:** Discovers and loads available tool functions from Python files within a specified directory. These tools can then be provided to the LLM for `query_with_tools` to enable dynamic capabilities. 
	* **Usage:** Retrieve a list of callable functions that the LLM can leverage. Usually this is sourced `from src.main import LLM_TOOL_DIR`. Tools should be placed in that directory. See [LM Studio Docs](https://lmstudio.ai/docs/python/agent/tools) for more info.
	* **Parameters:** 
		* `directory` (`str`): The file path to the directory containing the Python files that define the tools. 
	* **Returns:** A `list` of callable Python functions found in the specified directory, excluding private functions (those starting with `_`). 
	* **Raises:** `FileNotFoundError` if the specified directory does not exist.


## Main (src.main)
Main does not include very many functions useful for plugins. Instead it includes several valuable path constants which are used regularly in plugins. 
### Main Functions
* `identify_wakeword() -> bool`
	* **Description:** Returns True if the wake word "Hey Jarvis" is detected. Will run indefinitely until wakeword is detected. Also returns False if the user is deafened (no mic). 
	* **Usage:** Used in combination with `Config.get_data("deafened")` in an `if` statement to get user input after saying "Hey Jarvis"
	* **Example:** 
		```python
		if idenfify_wakeword() or Config.get_data("deafened"):
			command = Input.sst().lower()
		```

### Main Constants
* `SOURCE_DIR`: Represents the absolute path to the directory containing the current source file (`src` directory). `[Amalgam_Root]/src`

* `CORE_DIR`: Points to the root directory of the Amalgam project. `[Amalgam_Root]`

* `MODEL_DATA_DIR`: The directory where data for the intent recognition model is stored. `[Amalgam_Root]/intent_model_data`

* `USER_DATA_DIR`: The primary directory for all user-specific data, settings, and logs. `[Amalgam_Root]/user_data`

* `LLM_DATA_DIR`: Contains all data related to Large Language Models, including prompts and tool definitions. `[Amalgam_Root]/llm_data`

* `PLUGINS_DIR`: The directory where all Amalgam plugins are located. `[Amalgam_Root]/plugins`

* `VOSK_MODEL_DIR`: Specifies the directory where the VOSK speech recognition models are expected to be found. `[Amalgam_Root]/src/speech_recognition/model`

* `LLM_PROMPT_DIR`: Directory within `LLM_DATA_DIR` specifically for LLM prompt files.  `[Amalgam_Root]/llm_data/prompts`

* `LLM_TOOL_DIR`: Directory within `LLM_DATA_DIR` for LLM tool definitions (used for AI-powered plugin execution). `[Amalgam_Root]/llm_data/tools`

* `CONVERSATION_LOG_DIR`: The directory dedicated to storing logs of AI conversations. `[Amalgam_Root]/user_data/conversation_log`

* `PLUGIN_CONFIG_DIR`: Stores configuration files specific to individual plugins. `[Amalgam_Root]/user_data/plugin_config`

* `CONFIG_FILE`: The full path to Amalgam's main configuration file.  `[Amalgam_Root]/user_data/config.json`

* `LOG_DIR`: The directory designated for general application logs.  `[Amalgam_Root]/user_data/logs`

## Speech To Text / Text To Speech (src.speech_recognition.stt_tts)
Like `Config` this module contains static classes. The `Input` class provides static methods for getting Amalgam's input. The `Output` class provides static methods for generating an output. 

### Input
 * `Input.sst() -> str` 
	 * **Description:** Handles Amalgam's Speech-to-Text (SST) functionality, listening for user speech and converting it into a text string. 
	 * **Usage:** Obtain voice input from the user (or text if the microphone is disabled).
	 * **Example: ** `command = Input.sst().lower()`

### Output
In the Output you can also define that an output must be a specific colour. This is mostly used for successes/warnings/errors on top of using the (built-in) `logging` module.  

**Colour constants:**
- `GREEN` for success
- `YELLOW` for warning
- `RED` for error
- `BLUE` for information
- `RESET` to reset any given colours

* `Output.tts(text: str, colour: str = "\033[0m")`
    * **Description:** Converts the given text into speech using Amalgam's Text-to-Speech (TTS) engine. It also logs the spoken text to the console with an optional color.
    * **Usage:** Make Amalgam speak responses or information to the user.
    * **Parameters:**
        * `text` (`str`): The string of text to be spoken.
        * `colour` (`str`, optional): An ANSI escape code string to color the text in the console log. Defaults to no color (`"\033[0m"`).
    * **Example:**
        ```python
        # In a plugin's execute() method
        Output.tts("Hello there! How can I assist you?", Output.GREEN)
        ```
    * **Note:** If Amalgam is "muted" (configured via `Config.get_data("muted")`), the text will be logged but not spoken aloud.

* `Output.play_blip(count: int = 1)`
    * **Description:** Generates and plays a distinct "blip" sound, typically used as an auditory cue to indicate states like "listening" or "not listening."
    * **Usage:** Provide audio feedback to the user at specific points in interaction.
    * **Parameters:**
        * `count` (`int`, optional): The number of times the blip sound should be played. Defaults to `1`.
    * **Example:**
        ```python
        # To indicate Amalgam is ready to listen
        Output.play_blip()

        # To indicate Amalgam has finished listening
        Output.play_blip(2)
        ```