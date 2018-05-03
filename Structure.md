# Structure
The idea behind this library is that there should be no structural limits.

## Nesting
Any type of navigation, should be able to used inside any type of navigation.
If for some weird reason you want to put a tabbar inside a drawer, and in the second tab of that tabbar, you want another drawer, that's possible. Granted, you would never do something like that, but the library is structured in a way this is possible.

## Extending
The library comes with a number of navigation types out of the box. It currently has tab, drawer, stack, split and single view navigation. The single view in its turn can open a modal view, which can be any of these types as well. If for some reason this isn't enough, you can plug in your own navigation, without the need of forking the library. Another example would be if you'd like to use a custom tabbar or extend the one inside this library.