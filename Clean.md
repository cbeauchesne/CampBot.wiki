This command line will process all clean processors to objects given by a camptocamp url : 

```bash
campbot clean <url> <langs> --login=<login> --password=<password> [--delay=<seconds>]
```

* `<url>` is like `https://www.camptocamp.org/routes#w=940468`: all routes associated to waypoint `940468` will be cleaned. 
* `<langs`> is a comma-saprated list of langs, like `fr,de`. Clean procedure will impacts only this langs.

## Clean processors

* https://www.camptocamp.org/articles/996571
* Some letter capitalization
* Markdown cleaning

## Good advice 

`--delay` is the time between each API request. By default, it's 3s, which is very low. As it's time consuming, it's preferable to set `--delay` to a low value, as you will have to validate each modification : 

 ```bash
campbot clean https://www.camptocamp.org/routes#w=940468 --login=rabot --password=fake_pwd --delay=0.1
```

## Options

Add `--bbcode`at the end of command line: old BBCode tags will be replaced by markdown equivalent. No more usefull, except for your outings!