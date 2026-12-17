# AttendanceBuffer

Calculate attendance headroom and recovery scenarios for each course.

## Usage

Python 3.11+ · Standard library only · Runs offline

```sh
python main.py
python main.py --test
python main.py --example > input.json
python main.py input.json
```

Enter attended and held session counts. The threshold is a percentage strictly between 0 and 100. Assumes all future sessions count equally.

## Example input

```json
{
  "courses": {
    "AI": [
      7,
      10
    ],
    "Math": [
      9,
      10
    ]
  },
  "threshold": 75
}
```

## Example result

```json
{
  "AI": {
    "percent": 70.0,
    "must_attend": 2,
    "can_miss": 0
  },
  "Math": {
    "percent": 90.0,
    "must_attend": 0,
    "can_miss": 2
  }
}
```

## Reference check

The built-in test evaluates `output["AI"]["must_attend"] == 2 and output["Math"]["can_miss"] == 2` on the example result. Edit the input file to try your own data. Intended for small, well-formed inputs.

[Source and tests](main.py) · Developed with AI assistance.
