Welcome to the Patternizer wiki!

# Feature suggestions

Wild and crazy feature suggestions.

## Add function to allow for a inversion of a sub pattern (think upside down and so on).

```csharp
.When( p=> p.MovesDown().MovesUp().AllowInverse(Inverse.Vertical)
```

In the example above it would matter if you go up first and down later. It's like rotating the screen 180 degrees.