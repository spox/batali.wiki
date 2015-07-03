Provide a `Batali` file:

```ruby
Batali.define do
  source 'https://supermarket.chef.io'
  cookbook 'postgresql'
end
```

and then run:

```
$ batali update
```

in the same directory. It will destroy your `cookbooks` directory
by default.

_IT WILL DESTROY YOUR COOKBOOKS DIRECTORY BY DEFAULT_

You can make it not destroy your cookbooks directory by providing
a different path. A better idea is to not use the cookbooks directory.
Just ignore that sucker and let Batali do its thing.


## Commands

* [batali resolve]() - Resolve dependencies and produce `batali.manifest`
* [batali install]() - Install entries from the `batali.manifest`
* [batali update]()  - Perform `resolve` and then `install`
* [batali display]() - Show manifest information (cookbook names, versions, etc.)
