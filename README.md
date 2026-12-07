[![make.fun bounty](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Kopler12/gps-has-no-idea/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Kopler12/gps-has-no-idea/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

# The GPS Has No Idea Where You Are

A one-line entry for the make.fun bounty "The GPS Has No Idea Where You Are".

`main.py` writes exactly one line to `/output/entry.txt` — a single sentence
in the calm, helpful voice of a navigation unit talking to a driver who is
completely lost:

> Continue straight. I stopped knowing where we are twenty minutes ago, but
> one of us has to sound confident, and it isn't going to be you.

The humour comes from the situation itself: the machine keeps its chirpy,
unshakeable register even while quietly admitting it is bluffing, and the
driver is left holding the one job neither of them can do.

The line never offers a street name or a rescue turning, because the device
has quietly stopped believing in the route and kept only the tone of voice
that used to come with one.

## Run it

```sh
python3 main.py            # writes /output/entry.txt
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py   # writes /tmp/out/entry.txt
```

Standard library only; no dependencies.
