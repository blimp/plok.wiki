The `Plok::Searchable` makes models searchable by caching data from them into SearchIndex records. This page will help you provide the markup and controller endpoint to provide a form with an autocomplete to search those index records.

## Adding a search bar to the backend
### 1. Load in the necessary assets
```js
// app/assets/javascripts/backend/application.js
//= require jquery-ui/widgets/autocomplete
//= require jquery-ui.autocomplete.html.js
//= require plok/searchable
```
```scss
// app/assets/javascripts/backend/application.scss
@import 'plok/autocomplete';
```

### 2. Generate the backend search class
This will provide you with `Plok::Search::Backend`.
```bash
$ bin/rails g plok:search:class --namespace backend
    create  lib/plok/search/backend.rb
    create  spec/lib/plok/search/backend_spec.rb
```

### 3. Add a route + controller endpoint that can perform search queries
Add a query method that the backend can hit, and a route endpoint:
```ruby
# config/routes.rb
namespace :backend do
  get 'search' => 'search#query'
end
```

```ruby
# app/controllers/backend/search_controller.rb
class Backend::SearchController
  def query
    render json: Plok::Search::Backend
      .new(params[:term], namespace: 'backend', controller: self)
      .search
      .take(10)
  end
end
```

You can also provide a list of modules to search in (provided they are searchable):
```ruby
# app/controllers/backend/search_controller.rb
class Backend::SearchController
  def query
    render json: Plok::Search::Backend
      .new(params[:term], namespace: 'backend', controller: self)
      .search(modules: %w[Article Property])
      .take(10)
  end
end
```

### 4. Add markup for the search bar
You can make a form searchable by adding a `data-plok-searchable="true"` to a `<form>` element.
```html
<%= form_tag backend_search_path, method: :get, class: 'form-inline', data: { plok_searchable: true } do %>
  <%= text_field_tag :term, params[:term], class: 'form-control me-sm-2 no-focus', placeholder: t('b.search') %>
<% end %>
```

### 5. Copy and run missing Plok migrations
This provides access to `SearchIndex` and `SearchModule`
```bash
bin/rails plok_engine:install:migrations
bin/rails db:migrate && bin/rails db:migrate RAILS_ENV=test
```

## Building results for search queries
### Add `Plok::Searchable` to a module
The `namespace` is like a category that you need to define when calling instances of `Plok::Search::Base`. In this case
```ruby
# app/models/article.rb
class Article < ActiveRecord::Base
  include Plok::Searchable
  plok_searchable namespace: :backend, fields: [:title, :introduction]
end
```
The above will trigger an `after_save` hook on the model that will write a search index to the `search_indices` table.

If you have more complex data that is not directly callable on the `Article` instance, you can define the missing method in the model class. An example:
```ruby
class Article < ActiveRecord::Base
  include Plok::Searchable
  plok_searchable namespace: :backend, fields: [:title, :meta_description]

  # Plok will check if #meta_description is a DB column for this model.
  # If not, it will pick up on this method to retrieve the value for the
  # index it's trying to save.
  def meta_description
    meta.find_by(locale: 'nl').description)
  end
end
```

If you only want to save an index under certain conditions, you can use the optional `conditions` parameter to pass an array of methods that will be evaluated by `Enumerator#all?`:
```ruby
class Article < ActiveRecord::Base
  include Plok::Searchable
  plok_searchable namespace: 'backend',
    fields: [:project_code, :invoice_address, :delivery_address],
    conditions: [:active?]
end
```
Note that if `#active?` wouldn't exist on the model in the example above, you can just define it.

```ruby
class Article < ActiveRecord::Base
  include Plok::Searchable
  plok_searchable namespace: 'backend',
    fields: [:project_code, :invoice_address, :delivery_address],
    conditions: [:active?]

  def active?
    all_the_kings_horses? && all_the_kings_men?
  end
end
```

### Build search indices
Deletes all current indices, and rebuilds the entire cache based on all `SearchModule` records.
```bash
bin/rails plok:search:rebuild_indices
```
You can also pass a comma-separated list of modules to rebuild only those:
```bash
bin/rails plok:search:rebuild_indices modules=Article,Property
```

### Generating result objects
A result object represents one result in the autocomplete. It requires two things: Markup, and a little pseudo-controller class to provide and format its data. 

Both are created for you when you use the result object generator:
```bash
$ bin/rails g plok:search:result_object --namespace backend --name user
    create  lib/plok/search/result_objects/backend/user.rb
    create  app/views/plok/search/result_objects/backend/_user.html.erb
```