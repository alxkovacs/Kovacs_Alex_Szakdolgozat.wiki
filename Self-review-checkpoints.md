# Before we finalise our pull requests, we have to check these rules on our code: 

- [x] Use Padding instead of SizedBox.
- [x] Do not leave unnecessary comments, like todo comments, or function explaining. The code should have been explain itself.
- [x] Not using MediaQuery. Instead, use Expanded or FractionallySizedBox.
- [x] For MVVM, the data is stored in the viewmodel. The view should only contain display.
- [x] Outsource texts to the TranslationEN file.
- [x] Using navigation in viewModel.
- [x] The name of the function is always some action or verb that tells you where to use it in the operation.
- [x] Blank lines that have no explicit purpose are deleted.
- [x] The application should be responsive. No fixed values. Use FractionallySizedBox or Expanded widget with flex values.
- [x] Database operations should be outsourced to a separate service layer.
- [x] Each model should have a DTO.
- [x] Use null coalescing operator.
- [x] To use the viewmodel, we use the Provider package. ``` final signUpScreenViewModel = Provider.of<signUpScreenViewModel>(context); ```
- [x] Avoid more than one notifyListeners() call in one flow.


Last but not least, rebase to the target branch and update the belonging trello ticket.