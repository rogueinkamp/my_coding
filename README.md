## How I write Code

This document is an overview on the standards I use to write code.

I am an expert Python developer, but I have written code in Go, Rust, C, and many other languages.
The practices and coding styles of a good developer apply to any language, regardless of syntax.
Since I have most of my experience in Python, most of my examples will be in Python.
I am not going to provide examples for each bullet point.


General Principles

- Write code that is testable, separating I/O from logic
- Use automatic code formatters like Ruff or Black to prevent arguements about syntax preferences
- Prefer readability, but do not sacrifice performance
- Type hints are not optional
- Enforcing types is less problems later (prefer structured data wherever possible)
- More than a few Kwargs or return Args demands an object
- You will log fervently - it saves lives
- Functions should not be able to crash
- Poetry, PDM, & UV are good tools, and I use them whenver I can


This is what I mean when separating I/O. We can test `process_data`, we cannot test it if it is part of `do_stuff`
```python
# We can test this function
def process_data(data: str) -> None:
    return None

def do_stuff() -> None:
    with open(FILE, "r") as input_file:
        data = input_file.read()
    return process_data(data)
```

Sometimes a long list comprehension is hard to read, but if it is ncessary for performance, I will
add comments and/or documentation to describe it rather than refactor it to something possibly slower

Minor example below. I have written longer list comprehensions before, so this is not an extreme example,
but many have the urge to refactor this type of thing into new code. I resist that urge. Many times a list
comprehension is fundamental to python, offers great performance and succinct operations.


```python
return Ok(
    [
        i
        for i in device_objects
        if isinstance(i, Devices)
        and (
            "101" in getattr(i, "name", "") or
            "102" in getattr(i, "name", "")
        )
    ]
)
```

An exception to this is when we get nested for loops in a list comprehension

```python
pairs = [
    (user.id, perm.name) 
    for user in users if user.is_active 
    for perm in user.permissions if perm.level > 3
]
```

Structured data I will touch on briefly; I prefer libraries like [pydantic](https://docs.pydantic.dev/latest/) when the types of data matters. Otherwise, I will always try to use Pandas or Polars with `dtypes` specified for data. This is faster, and saves a lot of headaches later.


## A note on logging:

This section is getting it's own header because I will preach logging until the end of time. Logging saves time. It shows you when things succeed. It shows you when things fail, and when, and why. Logging *makes or breaks your program.* I do not consider an application complete without some kind of logging or better yet APM. 

Example of the logging I typically do:

```python
def do_stuff() -> None:
    """Do the things!"""
    logger.info("PROCESSING_DATA_FROM_API")
    try:
        data = api_get_data()
        identifier = data.get("id", None)
        if (data_len := len(data)) == 0:
            logger.warning("GET_DATA=False | len=%s", data_len)
            return None
        else:
            logger.info(
                "GET_DATA=True | len=%s identifier=%s",
                data_len,
                identifier
            )
        if validate_data(data):
            logger.info(
                "DATA_VALIDATED=True | data_len=%s identifier=%s", 
                data_len,
                identifier
            )
        else:
            logger.info(
                "DATA_VALIDATED=False | data_len=%s identifier=%s", 
                data_len,
                identifier
            )
    except Exception as err:
        logger.error(err, exc_info=config.trace)
        return None
```

As you can see here, some may call this over-logging. I do not. Many, many times I have been saved by this kind of logging. I use the library Rich for CLI applications, which highlights `True` and `False` so visually I can see whether things are working. That is not the most critical thing here though. The most critical thing here are the keywords like `GET_DATA` or `DATA_VALIDATED` - these are keywords that can be directly searched using Splunk or other logging systems. This will easily get investigators exactly the information they require, with the timestamps, and if there is a problem, you will be able to see exactly where the issue is in the code. Was it a probllem with the `api_get_data()` function not returning data? Or was it the data length? If we do encounter an exception, the detailed traceback is logged via `exc_info`.


## Functions should not be able to crash

I am a big fan of the Single Responsibility Principle, I try not to nest code, I do early returns, and I have read [How NASA Writes Code](https://kottke.org/23/06/how-nasa-writes-space-proof-code) as well as studied aviations sytems. While I do not write code that is this mission critical, I think we can all learn from these mission critical systems to develop the best code possible. One of the primary goals I have to this end is that functions should not be able to crash. A lofty goal. A lofty thing to say we can accomplish. True. No program is truly crash proof. Yet, we can do things to ensure that we work towards this, and we can dramtically decrease errors. I have written many applications in Python that have *never crashed* even during years of operations, as systemd processes, etc. and were never taken down except for server updates. How do we do this?

```python
INVALID_INPUT = -1
INVALID_PROCESSING_RESULT = -2
ERROR = 9

def handle_input(input: int) -> int:
    """Safely handle input."""
    # Type check the input right off the bat
    if not isinstance(input, int):
        return INVALID_INPUT
    # Everything else we do is wrapped in try, except
    try:
        result = process_input()
        # ensure we type check the result
        if isinstance(result, int):
            return result
        else:
            return INVALID_PROCESSING_RESULT
    # Catch General Exception always; accounts for everything we may not have thought of
    except Exception as err:
        logger.error(err, exce_info=True)
        return ERROR
```

Now unless `process_input` is some kind of C call or something that could cause a SEGFAULT, we have a very robust defensive code block here. Do note that logging is omitted from this for brevity, however that would be typically included as well. `process_input` could also be prone to an infinite loop, but if we were doing some kind of looping in that, if necessary we could use a threading Timer to prevent super long execution time if truly necessary. The point here is we have hit the Pareto principle and have accounted for 80% of the things that can potentailly go wrong in this code. If you continue to write all of your functions and classes in this way you end up with *highly stable* error free code, and combined with logging, you know when things go wrong precisely.

### Finaly note on error handling

One thing that I have taken from other languages like Rust and Go is their exceptional error handling, espeically Rust. Rust *requiring* you to handle your return types makes it very difficult to encounter errors that you are not prepared for. Python is able to replicate this, and it amounts to what I view as eloquent, fluent code, that is error free. One way to do this is by using Result types. You can create your own, but in the true spirit of Python someone has already created one for us to use via [Result Library](https://pypi.org/project/result/)

This allows you to write very nice code like this

```python
match update_device_name(device, new_name):
    case Ok("UPDATED_OK") as ok:
        logger.info(
            "UPDATE_DEVICE_NAME | device=%s new_name=%s result=%s",
            device,
            new_name,
            ok.value
        )
        report.info.append(ok.value)
        # proceed with operations
    case Ok("NO_UPDATE_NEEDED"):
        # proceed with operations or quit
        logger.info(
            "UPDATE_DEVICE_NAME | device=%s new_name=%s result=%s",
            device,
            new_name,
            ok.value
        )
        report.info.append(ok.value)
    # You can match on more specific errors here like the NEW_NAME_TYPE_ERROR as well
    case Err(err):
        report.errors.append(str(err))
        logger.error(err, exec_info=True)
        
def update_device_name(device: Device, new_name: str) -> (
    Ok[Literal["UPDATED_OK"]] | Ok[Literal["NO_UPDATE_NEEDED"]] | Err[str]
):
    """Update the device name."""
    try:
        if not isinstance(new_name, str):
            return Err(f"NEW_NAME_TYPE_ERROR:{type(new_name)}")
        if (existing_name := getattr(device, "name", None)) is None:
            return Err("DEVICE_NAME_NULL")
        elif existing_name == new_name:
            return Ok("NO_UPDATE_NEEDED")
        else:
            # <handle update here>
            return Ok("UPDATED_OK")
    except Exception as err:
        return Err(str(err))
```
