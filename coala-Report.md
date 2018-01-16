# Initial findings

https://travis-ci.org/SaiCyo/pytorch-CycleGAN-and-pix2pix/builds/329488966
https://clbin.com/6obJc
Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | FilenameBear, InvalidLinkBear, LineCountBear, LineLengthBear, SpaceConsistencyBear
| .yml  | LineLengthBear, YAMLLintBear
| .md   | LineLengthBear, MarkdownBear
| .rst  |
| .js   |
| .css  |
| .py   | PycodestyleBear
| .java |
| etc   |

[default]
bears = InvalidLinkBear, FilenameBear, coalaBear
files = **.yml, **.py, **.md
ignore = 
[yaml]
bears = LineLengthBear, YAMLLintBear
files = **.yml
[python]
bears = PycodestyleBear
files = **.py
[markdown]
bears = LineLengthBear, MarkdownBear
files = **.md

Which file types are not supported?

<file extensions from your first build which coala-quickstart ignored>

Which file types had errors? ...

## Errors

The command "docker run --volume=$(pwd):/app --workdir=/app coala/base:0.9 /bin/bash -c "coala-quickstart --ci; printf '# Quickstart generated .coafile: '; cat .coafile | curl -F 'clbin=<-' https://clbin.com 2>/dev/null; cat .coafile; echo '# End of .coafile'; coala --ci"

## Auto-fixes

https://clbin.com/IbaUB
https://clbin.com/cwImO