The issue is that there is no useful introspection data in cairo itself (see https://wiki.gnome.org/Projects/GObjectIntrospection/CairoProblem ), so the `haskell-gi` bindings are not useful at all in themselves. Luckily one can use the hand-written bindings in the `cairo` library without much effort. One can do so via the following function:
```haskell
-- | This function bridges gi-cairo with the hand-written cairo
-- package. It takes a `GI.Cairo.Context` (as it appears in gi-cairo),
-- and a `Render` action (as in the cairo lib), and renders the
-- `Render` action into the given context.
renderWithContext :: GI.Cairo.Context -> Render () -> IO ()
renderWithContext ct r = withManagedPtr ct $ \p ->
runReaderT (runRender r) (Cairo (castPtr p))
```

See https://github.com/haskell-gi/haskell-gi/blob/master/examples/advanced/Cairo.hs for a usage example.