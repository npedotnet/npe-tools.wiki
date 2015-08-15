# bag

.bag file encoder

## Usage

```
bag output.bag input.txt -r input_directory
```

## Options

|Option|Description|
|:-:|:-:|
|**-r** *input_directory*|Add files in directory recursively|

## Examples

### Add a file

```
bag test.bag test.txt
```

### Add a directory recursively

```
unbag test.bag -r test_directory
```
