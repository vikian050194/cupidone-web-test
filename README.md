# cupidone-web-test

Test data for test [cupidone][cupidone-gh] run on [cloudflare][cloudflare-dash].

Live demo is [here][cupidone-web-test].

Build command:
```
pip install --index-url https://test.pypi.org/simple/ --no-deps cupidone && cupidone build site cupidone-web-test
```

or

```
pip install --no-deps cupidone && cupidone build site cupidone-web-test
```

Build output:
```
site
```

Note

`cupidone` version is `>=0.8.0`

[cupidone-gh]: https://github.com/vikian050194/cupidone/
[cloudflare-dash]: https://dash.cloudflare.com/
[cupidone-web-test]: https://cupidone-web-test.pages.dev/
