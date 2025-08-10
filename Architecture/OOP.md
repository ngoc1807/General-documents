# OOP ( Object-Oriented Programming )

### Khái niệm chung

- Class là 1 kiểu dữ liệu, `1 khuôn mẫu` giúp mô hình hóa các đối tượng thực tế. Class sẽ có các thuộc tính (properties) và các phương thức (methods) tương ứng với thuộc tính và hành động thực tế bên ngoài.

- Nếu ta coi Class là 1 khuôn mẫu thì Object(đối tượng) là 1 thể hiện được tạo ra từ khuôn mẫu đó.

- Ví dụ: Lớp (Class) sẽ có các thể hiện là các Đối tượng(Object) như: BackendDeveloper, FrontendDeveloper, FullStackDeveloper.

### Object

- Đối tượng trong OOP bao gồm 2 thành phần chính:

- Thuộc tính (Attribute): là những thông tin, đặc điểm của đối tượng
  Phương thức (Method): là những hành vi mà đối tượng có thể thực hiện
- Để dễ hình dung, ta có một ví dụ thực tế về đối tượng là smartphone. Đối tượng này sẽ có:

- Thuộc tính: màu sắc, bộ nhớ, hệ điều hành…
  Phương thức: gọi điện, chụp ảnh, nhắn tin, ghi âm…

### Instance

- Một instance là một trường hợp cụ thế của class.

```
c1 = new Circle();
c2 = new Circle(2.0);
c3 = new Circle(3.0, "red");

```

Khi một instance được khai báo nhưng không được khởi tạo, nó giữ một giá trị đặc biệt gọi là null.

### Tính đóng gói (Encapsulation)

![Encapsulation](./assets/encapsulation-oop.png "Encapsulation")

- Tính đóng gói (Encapsulation) hay còn gọi là hiding information giúp gom nhóm lại các thuộc tính (properties), phương thức (methods) và nhiều thành phần khác thành một đối tượng hay một đơn vị.
- Tính đóng gói được triển khai bằng cách sử dụng access modifier: public, private, protected, internal.

```
- public: Có thể truy cập từ bất cứ đâu

- private : Chỉ có thể truy cập ở bên trong class

- protected : Chỉ có thể truy cập ở bên trong class và các class kế thừa từ class đó

- internal : Giống như public nhưng chỉ hạn chế trong 1 assembly.(nói các khác là cùng project)

```

NOTE:

- **internal** :

  - Ex:
    Tạo 1 project với loại Library Class
    Tạo class có chưa internal
    Build project để tạo file .dll
    Tạo 1 project mới với dạng bất ký như console, asp.net,...
    add file dll vừa tạo vào dự án này và bạn có thể thấy các method loại internal sẽ không thể truy cập ở đây.

  - EX : 1 ứng dụng U gọi 1 thư viện bên ngoài L.Trong thư viện L này có class C khai báo internal. Các class khác trong thư viện L này có thể truy cập class C này nhưng ứng dụng U thì không thể do khác assembly.

- Nếu khai báo lớp mà không chỉ ra phạm vi cụ thể thì phạm vi mặc định là internal.
- Nếu khai báo thành phần bên trong lớp mà không chỉ ra phạm vi cụ thể thì phạm vị mặc định là private.

### Tính kế thừa (Inheritance)

- Nó cho phép xây dựng một lớp mới dựa trên các định nghĩa của lớp đã có. Có nghĩa là lớp cha có thể chia sẽ dữ liệu và phương thức cho các lớp con. Các lớp con khỏi phải định nghĩa lại, ngoài ra có thể mở rộng các thành phần kế thừa và bổ sung thêm các thành phần mới. Tái sử dụng mã nguồn 1 cách tối ưu, tận dụng được mã nguồn. Một số loại kế loại kế thừa thường gặp: đơn kế thừa, đa kế thừa, kế thừa đa cấp, kế thừa thứ bậc.

- Khi bắt đầu xây dựng ứng dụng chúng ta sẽ bắt đầu thiết kế định nghĩa các lớp trước. Thông thường một số lớp có quan hệ với những lớp khác, chúng có những đặc tính giống nhau.

VD: 2 lớp Android, iPhone

- Mỗi lớp đều đại diện cho một loại smartphone khác nhau nhưng lại có những thuộc tính giống nhau như gọi điện, nhắn tin, chụp hình. Thay vì sao chép những thuộc tính này, ta nên đặt chúng vào một lớp chung gọi là lớp cha. Chúng ta có thể định nghĩa lớp cha – trong trường hợp này là Smartphone và có những lớp con kế thừa từ nó, tạo ra một mối quan hệ cha/con.

### Tính đa hình (Polymorphism)

- Tính đa hình là một hành động có thể được thực hiện bằng nhiều cách khác nhau. Đây lại là một tính chất có thể nói là chứa đựng hầu hết sức mạnh của lập trình hướng đối tượng.

- Hiểu một cách đơn giản hơn: Đa hình là khái niệm mà hai hoặc nhiều lớp có những phương thức giống nhau nhưng có thể thực thi theo những cách thức khác nhau.

- Ví dụ như ở phần trên, mỗi một smartphone kế thừa từ lớp cha Smartphone nhưng có thể lưu trữ dữ liệu trên cloud theo những cách khác nhau. Android lưu trữ bằng Google Drive iPhone lưu trên iCloud.

- Một ví dụ về đa hình trong thực tế. Ta có 2 con vật: chó, mèo. Cả 2 con vật này đều là lớp động vật. Nhưng khi ta bảo cả 2 động vật kêu thì con chó sẽ kêu gâu gâu, con mèo sẽ kêu meo meo.

- Vậy trong ví dụ chó, mèo xem như là các đối tượng. 2 con vật có thể hiểu cùng kêu nhưng theo các cách khác nhau.

### Tính trừu tượng (Abstraction)

- Tính trừu tượng giúp loại bỏ những thứ phức tạp, không cần thiết của đối tượng và chỉ tập trung vào những gì cốt lõi, quan trọng.

- Tính chất này được thể hiện qua việc sử dụng interface hoặc abstract class .

- Lưu ý: Câu thần chú Abstraction - Ẩn chi tiết, thể hiện tổng quan.
