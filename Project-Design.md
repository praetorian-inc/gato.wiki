
## Design

TODO: provide design info and help for would-be new contributors.

## Code Standards

TODO: Flake8, pep, documentation for functions

## Testing
### Manual testing

Since this tool is an enumeration and attack tool targeting GitHub, it is essential to test any new features manually. This will require creating test repositories and users to ensure the new functionality works as intended.

### Unit Tests

All new features must have unit tests written as part of the pull request. The unit tests must cover the passing, failure, and edge cases at a minimum.

### Integration Testing

Integration testing is performed on the `develop` and `main` branches on a nightly basis and when new features are added to the branches. Integration testing may also be carried out manually against proposed new features by maintainers.

