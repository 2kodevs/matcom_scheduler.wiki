The group commands `/models` and `/list_models` build a list containing the models available in the [source code](https://github.com/2kodevs/matcom_scheduler/tree/main/src/model). For more information about the models check [this](https://github.com/2kodevs/matcom_scheduler/wiki/model) wiki page. 

It also says which is the current model to be used and allows you to select one of those available.

[Line 16 to 27](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/model_selector.py#L16-L27) describes the callback function of the aforementioned commands.

[Line 33 to 56](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/model_selector.py#L33-L56) exposes a handler for the messages that matches the following regular expression in its python form:

```python
^/set(\w+)
```
That is, any message that contain a word of the form `/setSomething`.

Only group admins can use `/models` or `/list_models`, as well as change the current model.