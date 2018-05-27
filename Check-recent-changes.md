Check that last day modifications pass these tests : 
  
* History is filled
* No big deletions
* And all patterns present in the first message of topic where report should be posted
* and all corrections present in https://www.camptocamp.org/articles/996571

```batch
campbot check_rc --login=<login> --password=<password> [--delay=<seconds>]
```
