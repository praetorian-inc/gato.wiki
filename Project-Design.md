
## Design

TODO!

## Code Standards

All non-unit test code should have function documentation for the method, parameters, and return value. Additionally, all lines must be no longer than 79 characters.

## Testing
### Manual testing

Since this tool is an enumeration and attack tool targeting GitHub, it is essential to test any new features manually. This will require creating test repositories and users to ensure the new functionality works as intended. If you would like to discuss the test scenarios that would be helpful in ensuring your new contribution works, feel free to discuss this in the discussions section.

### Unit Tests

All new features must have unit tests written as part of the pull request. The unit tests must cover the passing, failure, and edge cases at a minimum.

### Integration Testing

Integration testing is performed on the `develop` and `main` branches on a nightly basis and when new features are added to the branches. Integration testing may also be carried out manually against proposed new features by maintainers.

