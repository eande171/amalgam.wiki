Amalgam offers several core plugins for media control, browser searching and interacting with Amalgam itself. 

# Amalgam Plugins
## Stop 
Pretty self-explanatory, this plugin **stops the Amalgam program** when triggered.

### Example Commands
- "Shut yourself down."
- "Turn yourself off."
- "Power down now."

---

## Reload Config
This plugin **reloads the configuration file**, ensuring that any changes made to the config apply to the entire program.

### Example Commands
- "Reload the config."
- "Refresh Amalgam's settings."
- "Update Amalgam's configuration."

---

## Save Config
This plugin **saves the current configuration file**, ensuring any changes you've made are permanently stored.

### Example Commands
- "Save the config."
- "Save changes to the config."
- "Make these changes permanent."
- "Save the settings."
- "Write settings to file."

---

## Retrain
This plugin **retrains Amalgam's intent recognition model**, allowing it to learn from updated or new data.

### Example Commands
- "Retrain the model."
- "Refresh intent data."
- "Rebuild intent recognition."

---

## Reload Plugins
This plugin **reloads Amalgam's plugins**. This is useful for applying changes to plugin code without restarting the entire program. *Note that it does not retrain anything.*

### Example Commands
- "Reload plugins."
- "Refresh extensions."
- "Restart modules."
- "Apply plugin changes."
- "Scan for new plugins."

# Browser
## Search
This plugin **opens your system's default browser search**, allowing you to perform a web search using voice commands.

### Example Commands
- "Open browser search."
- "Search the web."
- "Launch browser search."
- "Search online."
- "Go to web search."

# Media Control
## Play/Pause
This plugin **toggles the play/pause state of media** (audio/video) using your system's media controls.

### Example Commands
- "Play media."
- "Toggle media playback."
- "Play me some music."
- "Resume the song."
- "Hit play."

---

## Stop Media
This plugin **stops the currently playing media** (audio/video) using your system's media controls.

### Example Commands
- "Stop current media."
- "Stop playback."
- "Stop the music."
- "End the song."
- "Cease playback."

---

## Next Track
This plugin **skips to the next media track** (audio/video) using your system's media controls.

### Example Commands
- "Skip to next track."
- "Next song."
- "Advance to next media."
- "Go to the next track."
- "Play the next song."

---

## Previous Track
This plugin **skips to the previous media track** (audio/video) using your system's media controls.

### Example Commands
- "Skip to previous track."
- "Previous song."
- "Go back to previous media."
- "Play the previous song."
- "I want to hear the last track again."

---

## Volume Up
This plugin **increases the system's volume** using your media controls.

### Example Commands
- "Increase volume."
- "Turn up the volume."
- "Make it louder."
- "Volume up."
- "Raise the volume."

---

## Volume Down
This plugin **decreases the system's volume** using your media controls.

### Example Commands
- "Decrease volume."
- "Lower volume level."
- "Turn down the volume."
- "Make it quieter."
- "Volume down."

# LLM
**Note:** To access this, you **must** enable AI in the config and stop Amalgam from ignoring this module.

## AI Conversation
This plugin allows you to **have a continuous conversation with the local LLM**. You can speak freely, and Amalgam will respond using the configured Large Language Model. Conversations can also be logged to a file if enabled in the configuration.

### Example Commands
- "I'd like to talk to you."
- "Start a conversation."
- "Let's chat."
- "Can I ask you a question?"
- "Talk to me."

---

## Use AI
This plugin **activates "AI Mode,"** compelling Amalgam to use the local LLM and its available tools to interpret your commands and run plugins. This bypasses the standard intent recognition, allowing the LLM to directly orchestrate actions.

### Example Commands
- "I'd like to use AI."
- "Start AI mode."
- "Use AI."
- "Enable AI for plugins."
- "Turn on AI capabilities."

---

## Retire AI
This plugin **disables "AI Mode,"** preventing Amalgam from using the LLM and its tools to interpret commands and run plugins. This reverts Amalgam to its default intent recognition system.

### Example Commands
- "I'd like to stop using AI."
- "Disable AI mode."
- "Turn off AI capabilities."
- "Let's stop using AI for running plugins."