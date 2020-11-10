In this wiki you will know what a model is, and how to create a new one.

A model is a object that process the votes or calendars proposed by the users that take part to the discussion with [this](https://github.com/2kodevs/matcom_scheduler/wiki/Vote-and-Regiter-handler) and return a calendar what would represents the consensus of the discussion.

A abstract class named [`BaseModel`](https://github.com/2kodevs/matcom_scheduler/blob/main/src/model/base.py#L6-L68) was created to support the creations of several models. 

The methods that you need to implement to create a new model are `distance` and `merge`. You shouldn't change the rest as they are the core of the models. All methods are well documented with comments, so there is no need to explain them here. 

Now the steps to create a new model:

1. Create a `my_model.py` in `src/model` or in `src\model` for Windows users. We'll refer to the work within this file from now on.
1. Create a class that inherits from `BaseModel`. See [Positions](https://github.com/2kodevs/matcom_scheduler/blob/main/src/model/model.py) model for a good example. Pay attention to the way the docstring is written. You must respect that if you want your model description displayed nicely by the output of the `/models` command.
1. Implement `distance` and `merge` functions
