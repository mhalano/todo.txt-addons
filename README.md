# Add-ons for todo.txt cli

## addr

### Description

Add a new item with the same contexts and projects as the latest added item.

### Usage

```bash
$ todo.sh add do the dishes @kitchen +chores
1 do the dishes @kitchen +chores
TODO: 1 added.
$ todo.sh addr prepare dinner
2 prepare dinner +chores @kitchen
TODO: 2 added.
```

### Installation

```bash
cd ~/.todo.actions.d && \
    wget https://raw.githubusercontent.com/mhalano/todo.txt-addons/main/addr && \
    chmod +x addr
```
