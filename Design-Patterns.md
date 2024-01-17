Concepts relative to the way we organise our codebase.  


## Event Handlers

In order to ensure state and settings are properly reflected in all relevant places we have a series of handlers to propagate changes from different triggers. We want to avoid these propagation methods from referencing each other.  To do so, we create a single point of convergence to collect intentions of the input handlers and disseminate further.

### Input Handler
Methods to receive input actions from devices or UI elements. Establishes intention and sends to Settings Manager. 
### Setting Manager
Point of convergence. Updates and stores the intention for persistence.  Emits `setting_changed` signal with relevant properties.
### Effect Handler
Listens for `setting_changed` signal.  Processes property changes relevant to the GDScript's scope. Can emit signals for further cascading.
### Confirmation Handler
Receives signal after a setting has taken effect. This is used to close the loop confirming or alerting the outcome via console or UI if necessary.
### Example
|1|2|3|4|
|---|---|---|---|
|settings.[tscn\|gd]|settings_manager.gd|sound_manager.gd|sound_manager.gd|
|`_on_audio_slide_change`|`SettingsManager.set_value`|`_on_setting_changed`|`_on_volume_changed`|
|Receives UI element change event and calls `SettingsManager.set_value` with relevant properties and settings|Checks new value against current value to cancel circular event triggering.  Emits `setting_changed` with new values if values differ.|Sound manager receives signal in `_on_setting_changed` and adjusts the volume for the relevant bus. After volume change is completed, `volume_changed` signal is emitted.| Sound manager function `_on_volume_changed` receives signal and writes the current state to console.|

