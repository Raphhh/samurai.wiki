# How to create a module

## The import

Your module will be imported into Samurai with the help of [Composer](https://getcomposer.org/). So, your module must contain the composer.json and be immortable with composer logic. See Composer for more information.

## The config file

A module of Samurai must contain a specific config file at the root of its package. This file must be called ".samurai.json". 

The config file has the following structure:

```
{
    "name": "short name",
    "description": "description of what my module does",
    "tasks": [
        "class_name_1",
        "class_name_2"
    ],
    "dependencies": [
        "package_1",
        "package_2"
    ]
}
```

## The tasks

Samurai will instanciate and execute classes from your module. These classes are called "tasks".

This kind of class must implement Samurai\Task\ITask. 

They will receive also a [Pimple](http://pimple.sensiolabs.org/) container as first arg of them  constructor. So, these classes can extend simply Samurai\Task\Task. 

Your module must list the tasks that Samurai will execute. That means you need to specify the complete name of these classes in your config file.

## The dependencies

Your module can require to execute some other modules before its own tasks.

For exemple, a GitHub module needs to having execute Git before.

For such a require, you just need to specify the package in the dependencies of your config file.

