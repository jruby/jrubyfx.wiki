# What is this?
This document explains the extra syntactic sugar JRubyFX applies to JavaFX. All Java-style versions always work, this is just special ruby versions of the syntax.

# Creating classes (aka the DSL)
All classes (including custom controllers) that don't conflict with a name support construction in the DSL style as a snake_cased version of their names. See the Getting Started Guide for more details.

**Note:** the blocks are executed _in the context of the object_ and as such, local instance variables and methods of the creating class are not visible. you must save everything inside local variables

### Example

```ruby
obj = MyCustomControl.new(@some_data)
obj.other_data = get_other_data(@index)
```
is the same as

```ruby
cached = get_other_data(@index)
obj = my_custom_control(@some_data) do
    # self is what will become obj. we are inside the other object
    self.other_data = cached
end
```

but is not the same as
```ruby
obj = my_custom_control(@some_data) do
    self.other_data = get_other_data(@index)
    # here @index refers obj.instance_variable_get(:@index) and
    # get_other_data is MyCustomControl#get_other_data
end
```

# Enums and constants (including Color)
All JavaFX enums and some constants can be specified as a ruby symbol in setters and constructors. This includes most usages of `Color`.
If you have a constant or enum that is not being converted to a Java enum properly (easy to spot because of `Exception running Application: #<TypeError: cannot convert instance of class org.jruby.RubySymbol to _CLASS_TYPE_>`), it is proabbly a bug and please report it. Note that you must use either the `build` family of functions (`build`, `with`, and DSL _class_type_()), or the snake_cased= version of the setter. setProperty is not overridden in case you want to avoid conversions.

### Example
The following two lines are equivilent

```ruby
stage.init_style = :transparent
```

```ruby
stage.init_style = StageStyle::TRANSPARENT
```

Some Non-enum constants also work:
```ruby
timeline.cycle_count = :indefinite
```

# Duration
Any duration can be specified the java way (`Duration.millis(500)`) or with the monkey-patched Number class:

```ruby
500.ms # => Duration.millis(500)
2.sec # => Duration.seconds(2)
20.min # => Duration.minutes(20)
24.hrs # => Duration.hours(24)
1.hr # => Duration.hours(1)
```

# Animation
There are three types of animation syntaxes: Java style, multiple style, and single style. Java style is just java, use google for examples.

### Single Style
Animate is a method on the timeline:

```ruby
rectangle(x: 10, y: 40, width: 50, height: 50, fill: :red) do
        # note we must save this here as the property is
        # on the rectangle, not the timeline
        translate_x = translateXProperty
        timeline(cycle_count: :indefinite, auto_reverse: true) do
                # animates given property for given timeline
                # marks, over given values
                animate translate_x, 0.sec => 1.sec, 0 => 200
        end.play # play immediatly
end
```

### Multiple Style
This is for creating actual transition objects:

```ruby
transition = parallel_transition(:node => self) do
        rotate_transition(duration: 5.sec, angle: {0 => 360})
        fade_transition(duration: 5.sec, value: {0.0 => 1.0})
        scale_transition(duration: 5.sec, x: {0.0 => 1.0}, y: {0.0 => 1.0})
end
```

Some classes are probbably missing this, please report this.

# Builder methods
Many classes have automatic adding of children, like Panels and Timelines. To utilize, create the object inside one of the builders (build, with, or the DSL _class_name_). See the analog_clock example for details.

# Automatic adding
When you create an object inside another dsl-based method, it will automatically add the object as a child of the first. Ex:
```ruby
sp = stack_pane do
        label("hello!")
end
```

which is the same as:
```ruby
sp = stack_pane()
sp.children.add(label("hello!"))
```

However, if you DON'T want this behavior, append a ! to the end of the type. ex:

```ruby
border_pane do
        left label!("Hello Left!")
        right label!("Hello Right!")
end
```

# FXML Controllers

When creating controllers, `Controller.new` calls `initialize` after the FXML has been loaded. Nodes with fx:ids (or plain ids) can be accessed by class instance variables (ex. @my_grid_pane).

### Finding nodes

```ruby
@my_fx_id   # node or nil
find(css)   # returns one node or nil
find!(css)  # returns one node or raises an exception
css(css)    # returns all matching nodes or an empty array
scene[css]  # returns all matching nodes or an empty array
```