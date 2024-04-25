[FilamentPHP](https://filamentphp.com) is a free **administration** upgrade you have when going [TALL](https://tallstack.dev). They also did abstract their utilities to multiple repositories, such as [form](https://filamentphp.com/docs/forms) and [table](https://filamentphp.com/docs/tables) generation, as well as [actions](https://filamentphp.com/docs/actions) (modals) and [notifications](https://filamentphp.com/docs/notifications).

# Tips

## Best Practices

- During form fields data grabbing (submission), it's necessary to take out values quickly from the form's `getState()` method.
  - It is recommended to reset the form using fill method and right after using the fields.

## Prerequisite Knowledge

- Be careful when using a `$state` in a closure, as validations won't apply on them if it's reactive (live).
