We are happy to have people volunteer to translate the Rails guides into their own language.

If you want to translate the Rails guides in your own language, follows these steps:

* Fork this project (rails/docrails).
* Add a source folder for your own language, for example: *guides/source/it-IT* for Italian.
* Copy the contents of *guides/source* into your own language directory and translate them.
* Do NOT translate the HTML files, as they are automatically generated.

To generate the guides in HTML format cd into the *guides* direcotry then run (eg. for it-IT):

    bundle install
    bundle exec GUIDES_LANGUAGE=it-IT rake guides:generate:html

This will generate the guides in an *output* directory.

**NOTE**: The instructions are for Rails > 4. The Redcarpet Gem doesn't work with JRUBY.

Translation efforts we know about (various versions):

* **Italian**: [https://github.com/rixlabs/docrails](https://github.com/rixlabs/docrails)
* **Spanish**: [http://wiki.github.com/gramos/docrails](http://wiki.github.com/gramos/docrails)
* **Polish**: [http://github.com/apohllo/docrails/tree/master](http://github.com/apohllo/docrails/tree/master)
* **French** : [http://github.com/railsfrance/docrails](http://github.com/railsfrance/docrails)
* **Czech** : [https://github.com/rubyonrails-cz/docrails/tree/czech](https://github.com/rubyonrails-cz/docrails/tree/czech)
* **Turkish** : [https://github.com/ujk/docrails/tree/master](https://github.com/ujk/docrails/tree/master)
* **Korean** : [https://github.com/rubykr/docrails/tree/master](https://github.com/rubykr/docrails/tree/master), [https://github.com/rorlab/docrails/tree/master](https://github.com/rorlab/docrails/tree/master)
* **Simplified Chinese (Rails 3, deprecated)** : [https://github.com/ruby-china/rails-guides](https://github.com/ruby-china/rails-guides)
* **Simplified Chinese (Rails 4)** : [https://github.com/docs-china/rails/](https://github.com/docs-china/rails/)
* **Traditional Chinese (Edge Rails)** : [https://github.com/docrails-tw/guides](https://github.com/docrails-tw/guides)
* **Russian** : [https://github.com/morsbox/rusrails](https://github.com/morsbox/rusrails)
