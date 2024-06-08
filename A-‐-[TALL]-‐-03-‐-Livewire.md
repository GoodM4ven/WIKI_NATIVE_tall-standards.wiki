Laravel [Livewire](https://livewire.laravel.com) is a wrapper around `axios`, plus morphing techniques, in order to gift ordinary views their reactivity facade! Sure it's fake, but at least it's beautiful; and you get to keep your hair, as you don't need to learn one of those JS frakeworks!

# Tips

## Prerequisite Knowledge

- API calls can never be done from within Livewire in its persistent session setup. So the next time you spend 3 days trying to make `Http` facade work with API routes protected by [Sanctum](https://laravel.com/docs/sanctum), just remember that I bloody warned you.
  - Instead you should dispatch out to the front-end and `axios` from there, then you're free to send the results back. And don't worry about the security of exposing those public methods and properties, since we already did and created a [package](https://github.com/VPremiss/Livewire-Nonceable) for it!
    - So again, if there are data sent back to Livewire, it must be received by a public method. Securing those is essential.
  - Because of this, the current authentication flow is done via API and through the front-end as well.

## Precautions

- When dealing with `setTimeout` or [`setInterval`](https://developer.mozilla.org/en-US/docs/Web/API/setInterval) within Alpine, please remember that the context of `this` is gone! So, `this.$wire` is also not going to be defined, and therefore needed to be input as a **parameter** to the function, or use [`bind()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind) method to pass `this` itself along.

- Livewire method returns take time in a JS `Promise` and so they'd need to be `await`ed in `async` methods.
  - Most probably you'd save each return into an awaited JS variable and then use it freely.


# Learning Resources

## Courses

- [Livewire](https://livewire.laravel.com/screencasts/)