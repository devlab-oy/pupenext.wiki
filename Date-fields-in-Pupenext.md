There is two ways to display date fields in Pupenext.

## Pickadate

Pickadate is activated by adding a `enable_pickadate` call to the required view and adding a `pickadate` class to an input element.

```ruby
# _form.html.erb
<%= enable_pickadate %>

<%= form_for @person do |f| %>
  <%= f.text_field :birthday, class: :pickadate %>
<% end %>  
```

You can update the pickadate.js library with a rake task.

```bash
$ rake pickadate:update
```

## Traditional fields

If you need to use the traditional "three input fields" -method for dates, you must have `splittable_dates` enabled on the required field on your model. Then you can use `pupenext_date_field` form builder on that field.

```ruby
# person.rb
class Person < BaseModel
  include SplittableDates

  splittable_dates :birthday
end

# persons_controller.rb
def person_params
  params.require(:person).permit(
    birthday: [:day, :month, :year]    
  )
end

# _form.html.erb
<%= form_for @person do |f| %>
  <%= f.pupenext_date_field :birthday %>
<% end %> 
```