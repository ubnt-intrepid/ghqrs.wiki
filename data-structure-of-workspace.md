階層構造

```
workspace/
  |- root1/
        |- host1.com/
            |- repo1/
            |- repo2/
            | ...
        |- host2.com/
          ...
  |
  |- root2/
      |- host3.com/
      |- host1.com/
      ....

  |- repo4/
       - root_dir: Str
       - subpath: [Str]
       - vcs: Vcs

  |- repo5/
  | ...
```