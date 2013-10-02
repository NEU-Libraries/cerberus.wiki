Welcome to the drs-sufia-app wiki!

* [Using Modernizr with Rails](http://blog.endpoint.com/2013/05/using-modernizr-with-rails-asset.html)
* [jQuery XML Editor](https://github.com/UNC-Libraries/jquery.xmleditor)
* [Hydra Access Controls - `hydra-access-controls/lib/hydra/datastream`](https://github.com/projecthydra/hydra-head/tree/master/hydra-access-controls/lib/hydra/datastream)
* [Lesson: indexing hydra rights metadata into solr](https://github.com/projecthydra/hydra-head/wiki/Lesson:-indexing-hydra-rights-metadata-into-solr)
* [Custom Validations.  We'll need these for all of our data streams, probably.](http://stackoverflow.com/questions/11736786/rails-3-custom-validation)
* [Validation without ActiveRecord.  Important for us.](http://stackoverflow.com/questions/9816866/ruby-on-rails-how-to-validate-a-model-without-active-record)
* Creating a noid - `@batch_noid = Sufia::Noid.noidify(Sufia::IdService.mint)`
* Use this to write a basic pre-push hook that will only allow you to push your changes if you've got a fully passing test suite: http://lostechies.com/jasonmeridth/2009/09/10/git-local-pre-commit-hook/ Note that you'll need Git 1.8.2 or later to use this.  You may also want to change the last line from 'rake' to 'rake smoke_test', as this will run a considerably snappier custom subset of tests over the items most likely to change.  If you fiddle with jobs remember to actually test those changes.
* [Relevant to Departments](http://stackoverflow.com/questions/5107386/single-controller-multiple-inherited-classes-rails-3).  

### Creating the first parent collection on an empty repository
```irb
Loading development environment (Rails 3.2.13)
irb(main):001:0>  a = NuCollection.new(pid: 'neu:1', identifier: 'neu:1', title: 'Root Collection')
=> #<NuCollection pid:"neu:1", nu_title:["Root Collection"], nu_description:[""], nu_identifier:["neu:1"], depositor:nil>
irb(main):002:0>  a.rightsMetadata.permissions({group: 'public'}, 'read')
=> "read"
irb(main):003:0> a.rightsMetadata.permissions({person: "dev_email_account_here"}, 'edit')
=> "edit"
irb(main):004:0> a.save!
=> true
```