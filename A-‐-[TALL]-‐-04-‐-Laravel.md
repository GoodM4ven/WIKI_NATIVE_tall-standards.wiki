# Tips

## Helpers

- If you want the same mechanism by which `config()` keys are processed through a structured array, you can use the Laravel array helpers: `Arr::set()` and `Arr::get()` methods.
  - However, this counts on [`Arr::dot()`](https://laravel.com/docs/helpers#method-array-dot) and `Arr::undot()` to normalize with the array keys in the first place.


## Best Practices

- When trying to access input properties that are on a [`$request`](https://laravel.com/docs/requests), please do use `$request->input('propertyName')` method, instead of accessing it directly.

- Having a Facade setup instead of an ordinary service class gives performance and testing advantages to say the least.
  - Do not forget, however, that the actual class would have non-static methods. And they'll still work like they're static!

- // TODO There should not be any synchronization between migrations and models' data, because that's how migrations are migratable; stage-ing!


## Intellisense

- When providing `@method` hinting doc-blocks for [facade](https://laravel.com/docs/facades)s, make sure to consider even the inherited methods from other classes or their traits. By the way, this intellisense is crucial for testing frameworks and environments, plus analysis.


## Package Development

- [Packagist](https://packagist.org/) should only be pushed to upon new **releases**. Handle the notification webhook manually to do that. It would require the correct API [route](https://packagist.org/about#how-to-update-packages) and the secret, which can be found in your Packagist [profile](https://packagist.org/profile/).


# Our Standards

- The model `fillable` properties should be in the order that they're shown in the UI.
  - The property `casts` come after the `fillable` property on the model.

- There are no `fillable` property on [pivot](https://laravel.com/docs/eloquent-relationships#defining-custom-intermediate-table-models) models.

- Use `casts()` method instead of the property in case of non-static values.

- // TODO Use data
  - The property orders in the data trait is based on the migration's.
  - Updating a validation constraint in a model's data trait, must be accounted for in its migration as well; and vice-versa.


# Learning Resources

- [Laracasts](https://laracasts.com)

## Courses 
 
- [Video Streaming with Laravel](https://courses.martinbean.dev/video-streaming-with-laravel) by [Martin Bean](https://twitter.com/martinbean)
