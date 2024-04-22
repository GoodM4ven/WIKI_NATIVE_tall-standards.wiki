# Tips

## Package Development

- [Packagist](https://packagist.org/) should only be pushed to upon new releases. Handle the notification webhook manually to do that.
- Laravel's `config()` helper usages must be validated initially and always updated with the default values in the config file in case it was missing and could not be published easily. (Example: Within another 3rd party package!)

# Learning Resources

- [Laracasts](https://laracasts.com)

## Courses 
 
- [Video Streaming with Laravel](https://courses.martinbean.dev/video-streaming-with-laravel) by [Martin Bean](https://twitter.com/martinbean)
