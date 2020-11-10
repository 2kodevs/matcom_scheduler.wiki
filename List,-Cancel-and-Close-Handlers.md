## List

The [`/list`](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/list.py) group command shows the names of the users who has voted.

## Cancel 

[`/cancel`](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/cancel.py) has a private and a group handler.

### Private

As is stated in the [config](https://github.com/2kodevs/matcom_scheduler/wiki/Config-handler) wiki, the use of `/cancel` stop the discussion's configuration process.

### Group

Using `/cancel` in a group as an administrator cancels the current discussion if there is one, deleting all the data related to it.

## Close

This [handler](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/close.py) gets the votes of the users who voted in the current discussion, selects the current model, and sends the result of processing the votes using the model to the group. Let's get into the details:

1. [Line 19](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/close.py#L19) gets the votes:
```python
votes = [v for v in context.chat_data['voters'].values() if v]
```

2. [Line 20](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/close.py#L20) selects the current model:
```python
model = context.chat_data.get('model')
```

3. [Line 21](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/close.py#L21) get the result of processing the votes using the model.
```python
solution = use_model(votes, model)
```

This handler also delete all the data related to the discussion once the result is send.