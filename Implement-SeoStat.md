http://guides.rubyonrails.org/getting_started.html

0. Create a new application
```
[ec2-user@ip-10-0-0-195 ranking]$ ls
ranking
[ec2-user@ip-10-0-0-195 ranking]$ rails new ranking
```

1. Create a new resource
```
[ec2-user@ip-10-0-0-195 stat]$ cat config/routes.rb
Rails.application.routes.draw do
  get 'welcome/index'

  get 'welcome/helloworld'

  resources :posts
  resources :ranking
  # The priority is based upon order of creation: first created -> highest priority.
  # See how all your routes lay out with "rake routes".
```

2. Run bin/rake to see defined routes for all standard RESTful action.
```
[ec2-user@ip-10-0-0-195 stat]$ rake routes
            Prefix Verb   URI Pattern                   Controller#Action
     ranking_index GET    /ranking(.:format)            ranking#index
                   POST   /ranking(.:format)            ranking#create
       new_ranking GET    /ranking/new(.:format)        ranking#new
      edit_ranking GET    /ranking/:id/edit(.:format)   ranking#edit
           ranking GET    /ranking/:id(.:format)        ranking#show
                   PATCH  /ranking/:id(.:format)        ranking#update
                   PUT    /ranking/:id(.:format)        ranking#update
                   DELETE /ranking/:id(.:format)        ranking#destroy
[ec2-user@ip-10-0-0-195 stat]$ ls

    => Routing Error; initialized constant RankingController
```


3. Run bin/rails generate controller ranking
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
end

    => Unknown action; The action ‘new’ could not be found for RankingController
```

4. add ‘new’ definition in ranking_controller.rb
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end
end
    => Missing Template….
```

5. add ‘new’ template in views
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/new.html.erb
<h1>New Ranking</h1>
[ec2-user@ip-10-0-0-195 stat]$
```

6. change the template in views accordingly
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/new.html.erb
<%= form_for :ranking do |f| %>
<p>
<%= f.label :title %><br>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :text %><br>
<%= f.text_area :text %>
</p>

<p>
<%= f.submit %>
</p>
<% end %>
[ec2-user@ip-10-0-0-195 stat]$
```

7. change form tag target with url option
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rake routes
Running via Spring preloader in process 16624
            Prefix Verb   URI Pattern                   Controller#Action
     ranking_index GET    /ranking(.:format)            ranking#index
                   POST   /ranking(.:format)            ranking#create
       new_ranking GET    /ranking/new(.:format)        ranking#new
      edit_ranking GET    /ranking/:id/edit(.:format)   ranking#edit
           ranking GET    /ranking/:id(.:format)        ranking#show
                   PATCH  /ranking/:id(.:format)        ranking#update
                   PUT    /ranking/:id(.:format)        ranking#update
                   DELETE /ranking/:id(.:format)        ranking#destroy
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat  app/views/ranking/new.html.erb
<%= form_for :ranking, url: ranking_index_path do |f| %>
<p>
<%= f.label :title %><br>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :text %><br>
<%= f.text_area :text %>
</p>

<p>
<%= f.submit %>
</p>
<% end %>
[ec2-user@ip-10-0-0-195 stat]$

    => Unknown action
```

8. add ‘create’ definition in ranking_controller.rb
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end

    def create
render plain: params[:ranking].inspect
    end
end
[ec2-user@ip-10-0-0-195 stat]$

{"title"=>"First ranking!", "text"=>"This is my first ranking."}
```

9. generate model
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rails generate model Ranking title:string text:text
Running via Spring preloader in process 16858
      invoke  active_record
      create    db/migrate/20160410024005_create_rankings.rb
      create    app/models/ranking.rb
      invoke    test_unit
      create      test/models/ranking_test.rb
      create      test/fixtures/rankings.yml
[ec2-user@ip-10-0-0-195 stat]$
[ec2-user@ip-10-0-0-195 stat]$
[ec2-user@ip-10-0-0-195 stat]$
[ec2-user@ip-10-0-0-195 stat]$ ls app/models/
concerns/   .keep       post.rb     ranking.rb
[ec2-user@ip-10-0-0-195 stat]$ vi app/models/ranking.rb
[ec2-user@ip-10-0-0-195 stat]$ ls
app  bin  config  config.ru  db  Gemfile  Gemfile.lock  lib  log  public  Rakefile  README.md  README.rdoc  test  tmp  vendor
[ec2-user@ip-10-0-0-195 stat]$ cat app/models/ranking.rb
class Ranking < ActiveRecord::Base
end
[ec2-user@ip-10-0-0-195 stat]$ cat db/
development.sqlite3  migrate/             schema.rb            seeds.rb
[ec2-user@ip-10-0-0-195 stat]$ cat db/
development.sqlite3  migrate/             schema.rb            seeds.rb
[ec2-user@ip-10-0-0-195 stat]$ cat db/migrate/201604
20160409162918_create_posts.rb     20160410024005_create_rankings.rb
[ec2-user@ip-10-0-0-195 stat]$ cat db/migrate/20160410024005_create_rankings.rb
class CreateRankings < ActiveRecord::Migration
  def change
    create_table :rankings do |t|
      t.string :title
      t.text :text

      t.timestamps null: false
    end
  end
end
[ec2-user@ip-10-0-0-195 stat]$
```

10. migrate database table
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rake db:migrate
Running via Spring preloader in process 16871
== 20160410024005 CreateRankings: migrating ===================================
-- create_table(:rankings)
   -> 0.0012s
== 20160410024005 CreateRankings: migrated (0.0013s) ==========================
[ec2-user@ip-10-0-0-195 stat]$

Because you're working in the development environment by default, this command will apply to the database defined in the development section of your config/database.yml file. If you would like to execute migrations in another environment, for instance in production, you must explicitly pass it when invoking the command: bin/rake db:migrate RAILS_ENV=production.
```

11. migrate database table
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end

    def create
        @ranking = Ranking.new(params[:ranking])
@ranking.save
redirect_to @ranking
    end
end
[ec2-user@ip-10-0-0-195 stat]$

    => Forbidden Attribute Error
```

11. apply strong parameters for secure application
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end

    def create
        @ranking = Ranking.new(params.require(:ranking).permit(:title, :text))
@ranking.save
redirect_to @ranking
    end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end

    def create
        @ranking = Ranking.new(ranking_params)
@ranking.save
redirect_to @ranking
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

    => Unknown action
```

12. apply strong parameters for secure application
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def new
    end

    def create
        @ranking = Ranking.new(ranking_params)
@ranking.save
redirect_to @ranking
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$
```

13. add ‘show’ in the controller and create a view file
```
[ec2-user@ip-10-0-0-195 stat]$ cat  app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def show
        @ranking = Ranking.find(params[:id])
    end

    def new
    end

    def create
        @ranking = Ranking.new(ranking_params)
@ranking.save
redirect_to @ranking
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/show.html.erb
<p>
  <strong>Title:</strong>
  <%= @ranking.title %>
</p>

<p>
  <strong>Text:</strong>
  <%= @ranking.text %>
</p>
[ec2-user@ip-10-0-0-195 stat]$
```

14. add ‘index’ in the controller and create a view file
```
[ec2-user@ip-10-0-0-195 stat]$ cat  app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def index
@rankings = Ranking.all
    end

    def new
    end

    def create
        @ranking = Ranking.new(ranking_params)
@ranking.save
redirect_to @ranking
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/index.html.erb
<h1>Listing Ranking</h1>

<table>
  <tr>
    <th>Title</th>
    <th>Text</th>
  </tr>

  <% @rankings.each do |ranking| %>
    <tr>
      <td><%= ranking.title %></td>
      <td><%= ranking.text %></td>
    </tr>
  <% end %>
</table>
[ec2-user@ip-10-0-0-195 stat]$
```

15. add some validation
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/models/ranking.rb
class Ranking < ActiveRecord::Base
    validates :title, presence: true,
length: { minimum: 5 }
end
[ec2-user@ip-10-0-0-195 stat]$
```

15. error handling
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def index
@rankings = Ranking.all
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    def new
@ranking = Ranking.new
    end

    def create
        @ranking = Ranking.new(ranking_params)
if @ranking.save
    redirect_to @ranking
else
    render 'new'
end
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/new.html.erb
<%= form_for :ranking, url: ranking_index_path do |f| %>

  <% if @ranking.errors.any? %>
    <div id="error_explanation">
      <h2>
        <%= pluralize(@ranking.errors.count, "error") %>
prohibited this ranking from being saved:
      </h2>
      <ul>
        <% @ranking.errors.full_messages.each do |msg| %>
          <li><%= msg %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

<p>
<%= f.label :title %><br>
<%= f.text_field :title %>
</p>
<p>
<%= f.label :text %><br>
<%= f.text_area :text %>
</p>

<p>
<%= f.submit %>
</p>
<% end %>
[ec2-user@ip-10-0-0-195 stat]$
```

16. update Rankings
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def index
@rankings = Ranking.all
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    def new
@ranking = Ranking.new
    end

    def edit
@ranking = Ranking.find(params[:id])
    end

    def create
        @ranking = Ranking.new(ranking_params)
if @ranking.save
    redirect_to @ranking
else
    render 'new'
end
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/edit.html.erb
<h1>Editing ranking</h1>

<%= form_for :ranking, url: ranking_index_path(@ranking), method: :patch do |f| %>

<% if @ranking.errors.any? %>
    <div id="error_explanation">
      <h2>
        <%= pluralize(@ranking.errors.count, "error") %>
prohibited this ranking from being saved:
      </h2>
      <ul>
        <% @ranking.errors.full_messages.each do |msg| %>
          <li><%= msg %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <p>
    <%= f.label :title %><br>
    <%= f.text_field :title %>
  </p>

  <p>
    <%= f.label :text %><br>
    <%= f.text_area :text %>
  </p>

  <p>
    <%= f.submit %>
  </p>

<% end %>

<%= link_to 'Back', ranking_index_path %>
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def index
@rankings = Ranking.all
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    def new
@ranking = Ranking.new
    end

    def edit
@ranking = Ranking.find(params[:id])
    end

    def create
        @ranking = Ranking.new(ranking_params)
if @ranking.save
    redirect_to @ranking
else
    render 'new'
end
    end

    def update
        @ranking = Ranking.find(params[:id])
if @ranking.update(ranking_params)
    redirect_to @ranking
else
    render 'edit'
end
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$
```

17. using partials to clean up duplication in views
```
[ec2-user@ip-10-0-0-195 stat]$ diff app/views/ranking/new.html.erb app/views/ranking/edit.html.erb
1c1
< <%= form_for :ranking, url: ranking_index_path do |f| %>
---
> <h1>Editing ranking</h1>
3c3,5
<   <% if @ranking.errors.any? %>
---
> <%= form_for :ranking, url: ranking_path(@ranking), method: :patch do |f| %>
>
> <% if @ranking.errors.any? %>
16,28c18,32

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/_form.html.erb
<%= form_for @ranking do |f| %>

  <% if @ranking.errors.any? %>
    <div id="error_explanation">
      <h2>
        <%= pluralize(@ranking.errors.count, "error") %> prohibited
        this ranking from being saved:
      </h2>
      <ul>
        <% @ranking.errors.full_messages.each do |msg| %>
          <li><%= msg %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <p>
    <%= f.label :title %><br>
    <%= f.text_field :title %>
  </p>

  <p>
    <%= f.label :text %><br>
    <%= f.text_area :text %>
  </p>

  <p>
    <%= f.submit %>
  </p>

<% end %>
[ec2-user@ip-10-0-0-195 stat]$
```

18. destroy ranking
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rake routes
Running via Spring preloader in process 22018
            Prefix Verb   URI Pattern                   Controller#Action
     ranking_index GET    /ranking(.:format)            ranking#index
                   POST   /ranking(.:format)            ranking#create
       new_ranking GET    /ranking/new(.:format)        ranking#new
      edit_ranking GET    /ranking/:id/edit(.:format)   ranking#edit
           ranking GET    /ranking/:id(.:format)        ranking#show
                   PATCH  /ranking/:id(.:format)        ranking#update
                   PUT    /ranking/:id(.:format)        ranking#update
                   DELETE /ranking/:id(.:format)        ranking#destroy

[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
...
    def destroy
@ranking = Ranking.find(params[:id])
@ranking.destroy

redirect_to ranking_index_path
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$
```

19. destroy ranking
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    def index
@rankings = Ranking.all
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    def new
@ranking = Ranking.new
    end

    def edit
@ranking = Ranking.find(params[:id])
    end

    def create
        @ranking = Ranking.new(ranking_params)
if @ranking.save
    redirect_to @ranking
else
    render 'new'
end
    end

    def update
        @ranking = Ranking.find(params[:id])
if @ranking.update(ranking_params)
    redirect_to @ranking
else
    render 'edit'
end
    end

    def destroy
@ranking = Ranking.find(params[:id])
@ranking.destroy

redirect_to ranking_index_path
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/index.html.erb
<h1>Listing Ranking</h1>

<%= link_to 'New ranking', new_ranking_path %>
<table>
  <tr>
    <th>Title</th>
    <th>Text</th>
    <th colspan="3"></th>
  </tr>

  <% @rankings.each do |ranking| %>
    <tr>
      <td><%= ranking.title %></td>
      <td><%= ranking.text %></td>
      <td><%= link_to 'Show', ranking_path(ranking) %></td>
      <td><%= link_to 'Edit', edit_ranking_path(ranking) %></td>
      <td><%= link_to 'Destroy', ranking_path(ranking), method: :delete,
data: { confirm: 'Are you sure?' } %></td>
    </tr>
  <% end %>
</table>
[ec2-user@ip-10-0-0-195 stat]$
```

21. generate a model for Comments
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rails generate model Comment commenter:string body:text ranking:references
Running via Spring preloader in process 23311
      invoke  active_record
      create    db/migrate/20160410165250_create_comments.rb
      create    app/models/comment.rb
      invoke    test_unit
      create      test/models/comment_test.rb
      create      test/fixtures/comments.yml
[ec2-user@ip-10-0-0-195 stat]$
[ec2-user@ip-10-0-0-195 stat]$ cat app/models/comment.rb
class Comment < ActiveRecord::Base
  belongs_to :ranking
end
[ec2-user@ip-10-0-0-195 stat]$
[ec2-user@ip-10-0-0-195 stat]$ cat db/migrate/20160410165250_create_comments.rb
class CreateComments < ActiveRecord::Migration
  def change
    create_table :comments do |t|
      t.string :commenter
      t.text :body
      t.references :ranking, index: true, foreign_key: true

      t.timestamps null: false
    end
  end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ bin/rake db:migrate
Running via Spring preloader in process 23319
== 20160410165250 CreateComments: migrating ===================================
-- create_table(:comments)
   -> 0.0022s
== 20160410165250 CreateComments: migrated (0.0024s) ==========================

[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/models/ranking.rb
class Ranking < ActiveRecord::Base
    has_many :comments
    validates :title, presence: true,
length: { minimum: 5 }
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat config/routes.rb
Rails.application.routes.draw do
  get 'welcome/index'

  get 'welcome/helloworld'

  resources :posts
  resources :ranking
  resources :ranking do
    resources :comments
  end
  # The priority is based upon order of creation: first created -> highest priority.
  # See how all your routes lay out with "rake routes".
```

22. generate a controller for Comments
```
[ec2-user@ip-10-0-0-195 stat]$ bin/rails generate controller Comments
Running via Spring preloader in process 23387
      create  app/controllers/comments_controller.rb
      invoke  erb
      create    app/views/comments
      invoke  test_unit
      create    test/controllers/comments_controller_test.rb
      invoke  helper
      create    app/helpers/comments_helper.rb
      invoke    test_unit
      invoke  assets
      invoke    coffee
      create      app/assets/javascripts/comments.coffee
      invoke    scss
      create      app/assets/stylesheets/comments.scss
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/show.html.erb
<p>
  <strong>Title:</strong>
  <%= @ranking.title %>
</p>

<p>
  <strong>Text:</strong>
  <%= @ranking.text %>
</p>

<h2>Add a comment:</h2>
<%= form_for([@ranking, @ranking.comments.build)] do |f| %>
<p>
    <%= f.label :commenter %></br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.label :body %><br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.submit %>
</p>
<% end %>

<%= link_to 'Edit', edit_ranking_path(@ranking) %> |
<%= link_to 'Back', ranking_index_path %>
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ vi app/controllers/comments_controller.rb
[ec2-user@ip-10-0-0-195 stat]$ cat app/controllers/comments_controller.rb
class CommentsController < ApplicationController
    def create
        @ranking = Ranking.find(params[:ranking_id])
        @comment = @ranking.comments.create(comment_params)
        redirect_to ranking_path(@ranking)
    end

    private
        def comment_params
            params.require(:comment).permit(:commenter, :body)
        end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ vi app/views/ranking/show.html.erb
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/show.html.erb
<p>
  <strong>Title:</strong>
  <%= @ranking.title %>
</p>

<p>
  <strong>Text:</strong>
  <%= @ranking.text %>
</p>

<h2>Comments</h2>
<% @ranking.comments.each do |comment| %>
  <p>
    <strong>Commenter:</strong>
    <%= comment.commenter %>
  </p>

  <p>
    <strong>Comment:</strong>
    <%= comment.body %>
  </p>
<% end %>

<h2>Add a comment:</h2>
<%= form_for([@ranking, @ranking.comments.build]) do |f| %>
<p>
    <%= f.label :commenter %></br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.label :body %><br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.submit %>
</p>
<% end %>

<%= link_to 'Edit', edit_ranking_path(@ranking) %> |
<%= link_to 'Back', ranking_index_path %>
[ec2-user@ip-10-0-0-195 stat]$
```

22. refactoring - make a comment partial to extract showing all the comments
```
[ec2-user@ip-10-0-0-195 stat]$ vi app/views/comments/_comment.html.erb
[ec2-user@ip-10-0-0-195 stat]$ vi app/views/ranking/show.html.erb
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/comments/_comment.html.erb
<p>
  <strong>Commenter:</strong>
  <%= comment.commenter %>
</p>

<p>
  <strong>Comment:</strong>
  <%= comment.body %>
</p>
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/show.html.erb
<p>
  <strong>Title:</strong>
  <%= @ranking.title %>
</p>

<p>
  <strong>Text:</strong>
  <%= @ranking.text %>
</p>

<h2>Comments</h2>
<%= render @ranking.comments %>

<h2>Add a comment:</h2>
<%= form_for([@ranking, @ranking.comments.build]) do |f| %>
<p>
    <%= f.label :commenter %></br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.label :body %><br>
    <%= f.text_field :commenter %>
</p>
<p>
    <%= f.submit %>
</p>
<% end %>

<%= link_to 'Edit', edit_ranking_path(@ranking) %> |
<%= link_to 'Back', ranking_index_path %>
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat app/views/comments/_form.html.erb
<%= form_for([@ranking, @ranking.comments.build]) do |f| %>
  <p>
    <%= f.label :commenter %><br>
    <%= f.text_field :commenter %>
  </p>
  <p>
    <%= f.label :body %><br>
    <%= f.text_area :body %>
  </p>
  <p>
    <%= f.submit %>
  </p>
<% end %>
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/ranking/show.html.erb
<p>
  <strong>Title:</strong>
  <%= @ranking.title %>
</p>

<p>
  <strong>Text:</strong>
  <%= @ranking.text %>
</p>

<h2>Comments</h2>
<%= render @ranking.comments %>

<h2>Add a comment:</h2>
<%= render 'comments/form' %>

<%= link_to 'Edit', edit_ranking_path(@ranking) %> |
<%= link_to 'Back', ranking_index_path %>
[ec2-user@ip-10-0-0-195 stat]$
```

23. deleting comments
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/views/comments/_comment.html.erb
<p>
  <strong>Commenter:</strong>
  <%= comment.commenter %>
</p>

<p>
  <strong>Comment:</strong>
  <%= comment.body %>
</p>

<p>
  <%= link_to 'Destroy Comment', [comment.ranking, comment],
               method: :delete,
               data: { confirm: 'Are you sure?' } %>
</p>
[ec2-user@ip-10-0-0-195 stat]$ cat  app/controllers/comments_controller.rb
class CommentsController < ApplicationController
    def create
        @ranking = Ranking.find(params[:ranking_id])
        @comment = @ranking.comments.create(comment_params)
        redirect_to ranking_path(@ranking)
    end
    def destroy
        @ranking = Ranking.find(params[:ranking_id])
        @comment = @ranking.comments.find(params[:id])
        @comment.destroy
        redirect_to ranking_path(@ranking)
    end

    private
        def comment_params
            params.require(:comment).permit(:commenter, :body)
        end
end
[ec2-user@ip-10-0-0-195 stat]$
```

24. deleting associated objects
```
[ec2-user@ip-10-0-0-195 stat]$ cat app/models/ranking.rb
class Ranking < ActiveRecord::Base
    has_many :comments, dependent: :destroy
    validates :title, presence: true,
length: { minimum: 5 }
end
[ec2-user@ip-10-0-0-195 stat]$
```

25. Security - basic authentication
```
[ec2-user@ip-10-0-0-195 stat]$ cat  app/controllers/comments_controller.rb
class CommentsController < ApplicationController
    http_basic_authenticate_with name: "mjkim", password: "1234",
    only :destroy

    def create
        @ranking = Ranking.find(params[:ranking_id])
        @comment = @ranking.comments.create(comment_params)
        redirect_to ranking_path(@ranking)
    end
    def destroy
        @ranking = Ranking.find(params[:ranking_id])
        @comment = @ranking.comments.find(params[:id])
        @comment.destroy
        redirect_to ranking_path(@ranking)
    end

    private
        def comment_params
            params.require(:comment).permit(:commenter, :body)
        end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 stat]$ cat  app/controllers/ranking_controller.rb
class RankingController < ApplicationController
    http_basic_authenticate_with name:"mjkim", password: "1234",
    except: [:index, :show]

    def index
@rankings = Ranking.all
    end

    def show
@ranking = Ranking.find(params[:id])
    end

    def new
@ranking = Ranking.new
    end

    def edit
@ranking = Ranking.find(params[:id])
    end

    def create
        @ranking = Ranking.new(ranking_params)
if @ranking.save
    redirect_to @ranking
else
    render 'new'
end
    end

    def update
        @ranking = Ranking.find(params[:id])
if @ranking.update(ranking_params)
    redirect_to @ranking
else
    render 'edit'
end
    end

    def destroy
@ranking = Ranking.find(params[:id])
@ranking.destroy

redirect_to ranking_index_path
    end

    private
def ranking_params
    params.require(:ranking).permit(:title, :text)
end
end
[ec2-user@ip-10-0-0-195 stat]$

[ec2-user@ip-10-0-0-195 SeoStat]$ rake db:migrate:down VERSION=20160411194811 --trace
** Invoke db:migrate:down (first_time)
** Invoke environment (first_time)
** Execute environment
** Invoke db:load_config (first_time)
** Execute db:load_config
** Execute db:migrate:down
== 20160411194811 DropRankingsTable: reverting ================================
== 20160411194811 DropRankingsTable: reverted (0.0000s) =======================

** Invoke db:_dump (first_time)
** Execute db:_dump
** Invoke db:schema:dump (first_time)
** Invoke environment
** Invoke db:load_config
** Execute db:schema:dump
[ec2-user@ip-10-0-0-195 SeoStat]$ rake db:migrate:up VERSION=20160411194811 --trace
** Invoke db:migrate:up (first_time)
** Invoke environment (first_time)
** Execute environment
** Invoke db:load_config (first_time)
** Execute db:load_config
** Execute db:migrate:up
== 20160411194811 DropRankingsTable: migrating ================================
-- create_table(:rankings)
rake aborted!
StandardError: An error has occurred, this migration was canceled:
```

Pagination
```
[ec2-user@ip-10-0-0-195 SeoStat]$ vi Gemfile
[ec2-user@ip-10-0-0-195 SeoStat]$ bundle install
Fetching gem metadata from https://rubygems.org/...........
Fetching version metadata from https://rubygems.org/...
Fetching dependency metadata from https://rubygems.org/..
Resolving dependencies...
Using rake 11.1.2
Using i18n 0.7.0
Using json 1.8.3
Using minitest 5.8.4
Using thread_safe 0.3.5
Using builder 3.2.2
Using erubis 2.7.0
Using mini_portile2 2.0.0
Using rack 1.6.4
Using mime-types-data 3.2016.0221
Using arel 6.0.3
Using debug_inspector 0.0.2
Using bundler 1.11.2
Using byebug 8.2.4
Using coffee-script-source 1.10.0
Using execjs 2.6.0
Using thor 0.19.1
Using concurrent-ruby 1.0.1
Using multi_json 1.11.2
Using rubyzip 1.2.0
Using sass 3.4.22
Using tilt 2.0.2
Using spring 1.7.1
Using sqlite3 1.3.11
Installing will_paginate 3.1.0
Using rdoc 4.2.2
Using tzinfo 1.2.2
Using nokogiri 1.6.7.2
Using rack-test 0.6.3
Using mime-types 3.0
Using binding_of_caller 0.7.2
Using coffee-script 2.4.1
Using uglifier 3.0.0
Using sprockets 3.6.0
Using sdoc 0.4.1
Using activesupport 4.2.6
Using loofah 2.0.3
Using roo 2.3.2
Using mail 2.6.4
Using rails-deprecated_sanitizer 1.0.3
Using globalid 0.3.6
Using activemodel 4.2.6
Using jbuilder 2.4.1
Using rails-html-sanitizer 1.0.3
Using rails-dom-testing 1.0.7
Using activejob 4.2.6
Using activerecord 4.2.6
Using actionview 4.2.6
Using actionpack 4.2.6
Using actionmailer 4.2.6
Using railties 4.2.6
Using sprockets-rails 3.0.4
Using coffee-rails 4.1.1
Using jquery-rails 4.1.1
Using rails 4.2.6
Using sass-rails 5.0.4
Using web-console 2.3.0
Using turbolinks 2.5.3
Bundle complete! 14 Gemfile dependencies, 58 gems now installed.
Use `bundle show [gemname]` to see where a bundled gem is installed.
[ec2-user@ip-10-0-0-195 SeoStat]$
```

1. CHALLENGE: import file UTF-8 problem (spaced words)
```
vim +"set nobomb | set fenc=utf8 | x" filename.txt
```

2. CHALLENGE: Database table schema change
```
[ec2-user@ip-10-0-0-195 migrate]$ rake db:migrate:up VERSION=20160411200142
(in /home/ec2-user/code/SeoStat)
== 20160411200142 CreateRankings: migrating ===================================
-- create_table(:rankings)
rake aborted!
StandardError: An error has occurred, this migration was canceled:

SQLite3::SQLException: table "rankings" already exists: CREATE TABLE "rankings" ("id" INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, "search_date" varchar, "search_site" varchar, "search_keyword" varchar, "search_market" varchar, "search_location" varchar, "search_device" varchar, "google" integer, "google_base_rank" integer, "yahoo" integer, "bing" integer, "google_url" varchar, "yahoo_url" varchar, "bing_url" varchar, "advertiser_competition" decimal, "global_monthly_searches" integer, "regional_monthly_searches" integer, "cdc" decimal, "tags" varchar, "created_at" datetime NOT NULL, "updated_at" datetime NOT NULL)


[ec2-user@ip-10-0-0-195 SeoStat]$ pwd
/home/ec2-user/code/SeoStat
[ec2-user@ip-10-0-0-195 SeoStat]$ sqlite3 db/development.sqlite3
SQLite version 3.7.17 2013-05-20 00:56:22
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> drop table rankings;
sqlite> .quit
[ec2-user@ip-10-0-0-195 SeoStat]$ sqlite3 db/development.sqlite3
SQLite version 3.7.17 2013-05-20 00:56:22
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .tables
rankings           schema_migrations
sqlite>

[ec2-user@ip-10-0-0-195 migrate]$ rake db:migrate:up VERSION=20160411200142 --trace
(in /home/ec2-user/code/SeoStat)
** Invoke db:migrate:up (first_time)
** Invoke environment (first_time)
** Execute environment
** Invoke db:load_config (first_time)
** Execute db:load_config
** Execute db:migrate:up
== 20160411200142 CreateRankings: migrating ===================================
-- create_table(:rankings)
   -> 0.0014s
== 20160411200142 CreateRankings: migrated (0.0016s) ==========================

** Invoke db:_dump (first_time)
** Execute db:_dump
** Invoke db:schema:dump (first_time)
** Invoke environment
** Invoke db:load_config
** Execute db:schema:dump
[ec2-user@ip-10-0-0-195 migrate]$

[ec2-user@ip-10-0-0-195 migrate]$ cat 20160411200142_create_rankings.rb
class CreateRankings < ActiveRecord::Migration
  def up
    create_table :rankings do |t|
      t.string :search_date
      t.string :search_site
      t.string :search_keyword
      t.string :search_market
      t.string :search_location
      t.string :search_device
      t.integer :google
      t.integer :google_base_rank
      t.integer :yahoo
      t.integer :bing
      t.string :google_url
      t.string :yahoo_url
      t.string :bing_url
      t.decimal :advertiser_competition
      t.integer :global_monthly_searches
      t.integer :regional_monthly_searches
      t.decimal :cdc
      t.string :tags

      t.timestamps null: false
    end
  end

  def down
    drop_table :rankings
  end
end
[ec2-user@ip-10-0-0-195 migrate]$
```

3. CHALLENGE: Query performance test
```
mysql> select search_date, avg(google) * avg(global_monthly_searches) / max(global_monthly_searches) as google, avg(yahoo) * avg(global_monthly_searches) / max(global_monthly_searches) as yahoo , avg(bing) * avg(global_monthly_searches) / max(global_monthly_searches) as bing
    -> from highest_ranks
    ->
    -> group by search_date;
+-------------+----------------+----------------+----------------+
| search_date | google         | yahoo          | bing           |
+-------------+----------------+----------------+----------------+
| 2016-02-01  | 0.088681974301 | 0.011796323391 | 0.011796323391 |
| 2016-02-02  | 0.091839477389 | 0.011408770682 | 0.011408770682 |
| 2016-02-03  | 0.090063945204 | 0.010762849497 | 0.010762849497 |
| 2016-02-04  | 0.090160082314 | 0.011644607021 | 0.011644607021 |
| 2016-02-05  | 0.089007939177 | 0.012110271131 | 0.012110271131 |
| 2016-02-06  | 0.090843557054 | 0.011748254840 | 0.011748254840 |
| 2016-02-07  | 0.089230256235 | 0.012700613051 | 0.012700613051 |
| 2016-02-08  | 0.088145709504 | 0.011030230823 | 0.011030230823 |
| 2016-02-09  | 0.089031973455 | 0.011519929210 | 0.011519929210 |
| 2016-02-10  | 0.089589268243 | 0.012590956664 | 0.012590956664 |
| 2016-02-11  | 0.090902140604 | 0.013670996968 | 0.013670996968 |
| 2016-02-12  | 0.089988838090 | 0.012446751003 | 0.012446751003 |
| 2016-02-13  | 0.089497637561 | 0.011812846959 | 0.011812846959 |
| 2016-02-14  | 0.087740131085 | 0.011914992633 | 0.011914992633 |
| 2016-02-15  | 0.089638838939 | 0.011656624158 | 0.011656624158 |
+-------------+----------------+----------------+----------------+
15 rows in set (0.08 sec)
mysql>

mysql> select search_date, avg(global_monthly_searches) / max(global_monthly_searches) as fomula,  avg(google)  as google, avg(yahoo) as yahoo , avg(bing) as bing
    -> from highest_ranks
    -> group by search_date;
+-------------+------------+---------+--------+--------+
| search_date | fomula     | google  | yahoo  | bing   |
+-------------+------------+---------+--------+--------+
| 2016-02-01  | 0.00371029 | 23.9016 | 3.1794 | 3.1794 |
| 2016-02-02  | 0.00371029 | 24.7526 | 3.0749 | 3.0749 |
| 2016-02-03  | 0.00371029 | 24.2741 | 2.9008 | 2.9008 |
| 2016-02-04  | 0.00371029 | 24.3000 | 3.1385 | 3.1385 |
| 2016-02-05  | 0.00371029 | 23.9895 | 3.2640 | 3.2640 |
| 2016-02-06  | 0.00371029 | 24.4842 | 3.1664 | 3.1664 |
| 2016-02-07  | 0.00371029 | 24.0494 | 3.4231 | 3.4231 |
| 2016-02-08  | 0.00371029 | 23.7571 | 2.9729 | 2.9729 |
| 2016-02-09  | 0.00371029 | 23.9960 | 3.1049 | 3.1049 |
| 2016-02-10  | 0.00371029 | 24.1462 | 3.3935 | 3.3935 |
| 2016-02-11  | 0.00371029 | 24.5000 | 3.6846 | 3.6846 |
| 2016-02-12  | 0.00371029 | 24.2538 | 3.3547 | 3.3547 |
| 2016-02-13  | 0.00371029 | 24.1215 | 3.1838 | 3.1838 |
| 2016-02-14  | 0.00371029 | 23.6478 | 3.2113 | 3.2113 |
| 2016-02-15  | 0.00371029 | 24.1595 | 3.1417 | 3.1417 |
+-------------+------------+---------+--------+--------+
15 rows in set (0.06 sec)
mysql>

mysql> select search_date, max(global_monthly_searches) from highest_ranks where search_date between '2016-02-01' and '2016-02-02' group by search_date;
+-------------+------------------------------+
| search_date | max(global_monthly_searches) |
+-------------+------------------------------+
| 2016-02-01  |                        90500 |
| 2016-02-02  |                        90500 |
+-------------+------------------------------+
2 rows in set (0.00 sec)

mysql> select search_date, avg(global_monthly_searches) / max(global_monthly_searches) from highest_ranks where search_date between '2016-02-01' and '2016-02-02' group by search_date;
+-------------+-------------------------------------------------------------+
| search_date | avg(global_monthly_searches) / max(global_monthly_searches) |
+-------------+-------------------------------------------------------------+
| 2016-02-01  |                                                  0.00371029 |
| 2016-02-02  |                                                  0.00371029 |
+-------------+-------------------------------------------------------------+
2 rows in set (0.00 sec)

mysql> select search_date, avg(google) as google, avg(yahoo) as yahoo , avg(bing) as bing
    -> from highest_ranks
    -> where search_date between '2016-02-01' and '2016-02-02'
    -> group by search_date;
+-------------+---------+--------+--------+
| search_date | google  | yahoo  | bing   |
+-------------+---------+--------+--------+
| 2016-02-01  | 23.9016 | 3.1794 | 3.1794 |
| 2016-02-02  | 24.7526 | 3.0749 | 3.0749 |
+-------------+---------+--------+--------+
2 rows in set (0.01 sec)
mysql>

mysql> select search_date, avg(google) as google, avg(yahoo) as yahoo , avg(bing) as bing, avg(global_monthly_searches), max(global_monthly_searches)
    -> from highest_ranks
    -> where search_date between '2016-02-01' and '2016-02-02'
    -> group by search_date;
+-------------+---------+--------+--------+------------------------------+------------------------------+
| search_date | google  | yahoo  | bing   | avg(global_monthly_searches) | max(global_monthly_searches) |
+-------------+---------+--------+--------+------------------------------+------------------------------+
| 2016-02-01  | 23.9016 | 3.1794 | 3.1794 |                     335.7814 |                        90500 |
| 2016-02-02  | 24.7526 | 3.0749 | 3.0749 |                     335.7814 |                        90500 |
+-------------+---------+--------+--------+------------------------------+------------------------------+
2 rows in set (0.01 sec)

mysql>
mysql>
mysql>
mysql>
```

3. CHALLENGE: Gem roo spreadsheet

4. CHALLENGE: Radio button checked
!!

4. Limitation: CSV Input file is not flexible