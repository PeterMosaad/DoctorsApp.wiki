Carthage is the Dependency Management tool, so in order to compile the project will need to run:
`carthage update --platform iOS --cache-builds`

# Below is brief explanation about the project:

## - External Libraries used:
* _Alamofire:_ for HTTP client.
* _Unbox:_ for JSON parsing
* _MBProgressHUD:_ for showing loading view.
* AlamofireImage:_ for images lazy loading
* SwiftLocation:_ For detecting current user location

# - Application main architectural pattern:
I choose to design the app using **MVP** pattern 
Dependency injection is mainly applied, and a simplified Dependency injection container is used (DependeciesProvider)

# - Testability:
Application source is 100% testable and code is designed for testability support.

# - Application layers:
## - API:
* `APIClient`: Is main API call provider
* `AuthenticationAPIClient`: Provides API calls for authentication 
* `SearchDoctorsAPIClient`: Provides search API REST calls.
## - Providers:
* `CachingProvider`: For saving successful queries.
* `AuthenticationProvider`: Responsible for authentication logic implementation
* `DoctorsProvider`: Responsible of Search Doctor business logic flows.
* `DoctorsViewModelBuilder`: Responsible of Doctor's poster URL generation and contains ViewModel.
* `DependeciesProvider`: Is basically Dependency injection container
## - Presneters:
* `SearchDoctorPresenter`
* `DoctorsListPresenter`
## - ViewControllers:
* `SearchDoctorsViewController`
* `DoctorsListViewController`

# - Application flows:
## - Search for Doctor:
From  SearchDoctorsViewController on search button clicked, a signal sent to SearchDoctorPresenter then presenter is contacting DoctorProvider which is using SearchDoctorAPIClient to retrieve results from backend API, then presenter signals back view controller to open DoctorsListViewController.
## - List Doctors:
After  DoctorsListViewController initialization update Doctor List is triggered, then a signal passed to  DoctorListPresenter and its building a list of DoctorViewModel  to be passed back to view controller to draw Doctors list.