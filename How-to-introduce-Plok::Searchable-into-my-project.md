# How to introduce Plok::Searchable into my project

The `Plok::Searchable` module will cache records of searchable data from the m
Adds functionality to make models searchable using configurable modules + indices.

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

### 2. Add a route + controller endpoint that can perform search queries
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
    render json: Plok::Search::Backend.new(params[:term], controller: self).search
  end
end
```

### 3. Add markup for the search bar
```html
<%= form_tag backend_search_path, method: :get, id: 'search', class: 'form-inline' do %>
  <%= text_field_tag :term, params[:term], class: 'form-control me-sm-2 no-focus', placeholder: t('b.search') %>
<% end %>
```
### 4. Copy and run missing Plok migrations
This provides access to `SearchIndex` and `SearchModule`
```bash
bin/rails plok_engine:install:migrations
bin/rails db:migrate && bin/rails db:migrate RAILS_ENV=test
```

## Building results for search queries
### Add `Plok::Searchable` to a module
#### TODO

### Build search indices
```bash
bin/rails plok:search:rebuild_indices
```

### Create result objects
#### TODO

## Adding other search bars to a different namespace
### TODO