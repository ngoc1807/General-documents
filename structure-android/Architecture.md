# Architecture Android

- `UI Layer`

  - `View`
  - `View Model`

- `Domain Layer` :

  - Đóng gói các `business logic` có thể tái sử dụng, hoặc 1 `business logic` có thể tái sử dụng cho nhiều `ViewModel`

  - Mỗi trường hợp chỉ nên chịu trách nhiệm với 1 chức năng duy nhất
  - Không được chứa dữ liệu có thể thay đổi, nếu có thay đổi xử lý trong `UI` hoặc `Data Layers`

    - UseCase :

      - Đặt tên: Verb + now/what(optinal) + UseCase.
        Ex: `FormatDateUseCase`, `LogOutUserUseCase`, `GetLatestNewsWithAuthorsUseCase` or `MakeLoginRequestUseCase`

      - Nhận repository từ tầng `DataLayer` và cả `UseCase` khác

        ```
        class GetLatestNewsWithAuthorsUseCase(
            private val newsRepository: NewsRepository,
            private val authorsRepository: AuthorsRepository,
            private val formatDateUseCase: FormatDateUseCase
          ) {
                private val formatter = SimpleDateFormat(
                userRepository.getPreferredDateForm(),
                userRepository.getPreferredLocale()
                )

                operator fun invoke(date: Date):String {
                return formatter.format(date)
            }
           }
        ```

        -

      -
      -

- Data Layer
  - Repository
