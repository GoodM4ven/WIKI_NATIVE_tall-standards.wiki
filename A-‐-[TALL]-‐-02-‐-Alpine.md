[AlpineJS](https://alpinejs.dev) puts HTMX to shame, that it was there before it and will be there after it's dead!

# Tips

## Precautions

- When dealing with `setTimeout` or [`setInterval`](https://developer.mozilla.org/en-US/docs/Web/API/setInterval), please remember that the context of `this` is gone! So, `this.anyAlpineVariable` or anything else in Alpine is also not going to be defined, and therefore needed to be input as a **parameter** to the function, or use [`bind()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method to pass `this` itself along.

- Wrapping Alpine directives that contain direct JS code, like [`x-init`](https://alpinejs.dev/directives/init) in a closure is very much recommended as well: `x-init="() => {doSomething(); doAnother();}"`.

- When you have [`x-data`](https://alpinejs.dev/directives/data) inlined, you might encounter issues with double-quotes (`""`) breaking the attribute's. The solution is to use a pair of single-quotes (`''`) or (back ticks) for strings inside the value. And then, in some rare cases, you can also rely on Blade to have indented single-quotes inside each others like this: `.post('{{ route('login') }}', ...)`.

## Best Practices

- Should you go for a separate data JS file, DO NEVER USE x-init on the outside (within Blade), but rather the internal `init()` function instead. Having both will cause conflicts and hard bugs to detect!

## Coding Style

- Using the dedicated `x-init` is recommended, to distinguish it from the other methods in `x-data`.

- You're free to inline `x-data` object and write the tall code! But when the feature is ready, link it into an [`Alpine.data()`](https://alpinejs.dev/globals/alpine-data) file.