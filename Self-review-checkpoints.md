# Before we finalise our pull requests, we have to check these rules on our code: 

- [ ] Do not leave unnecessary comments, like todo comments, or function explaining. The code should have been explain itself.
- [ ] Outsource texts to the TranslationEN file.
- [ ] The name of the function is always some action or verb that tells you where to use it in the operation.
- [ ] Blank lines that have no explicit purpose are deleted.
- [ ] The application should be responsive. No fixed values. Use FractionallySizedBox or Expanded widget with flex values.
- [ ] Database operations should be outsourced to a separate service layer.
- [ ] Use null coalescing operator.
- [ ] To use the viewmodel, we use the Provider package. ``` final signUpScreenViewModel = Provider.of<signUpScreenViewModel>(context); ```

Last but not least, rebase to the target branch.

- [ ] Mercury
- [x] Venus
- [x] Earth (Orbit/Moon)
- [x] Mars
- [ ] Jupiter
- [ ] Saturn
- [ ] Uranus
- [ ] Neptune
- [ ] Comet Haley
