**Data binding**: Các control hiển thị dữ liệu sẽ tự động được cập nhật mỗi khi dữ liệu bị thay đổi.

**View Class**: 
-	Định nghĩa cấu trúc và diện mạo của chương trình mà người dùng thấy trên màn hình
-	Mã code-behind được xem là lý tưởng khi chỉ có Constructor đi kèm với InitializeComponent()
-	Tuy nhiên, khi giao diện cần xử lý mà làm việc với XAML là khó khan, vd animations phức tạp
-	Views tác động đến ViewModel thông qua DataContext
-	Các Controls trong View là dữ liệu rang buộc để các Properties và Command đươc tiếp xúc ở ViewModel
-	Có thể dùng Validation rules khi tiếp nhận dữ liệu đầu vào từ người dùng trên Views.

**ViewModel Class**:
-	Tham chiếu đến lớp **Model**.
-	Không tham chiếu đến lớp View.
-	Không định nghĩa giao diện của chương trình nên tất nhiên không được chứa lớp cơ sở nào của WPF.
-	ViewModel triển khai các Properties và Command mà lớp View ràng buộc.
-	Thông báo sự thay đổi nào tới View thông qua sự kiện notification qua interface: INotifyPropertyChanged và **INotifyCollectionChanged**.
-	Là trung gian giữa View và Model.
-	ViewModel cũng có thể ràng buộc dữ liệu đầu vào thông qua các interface IDataErrorInfo và INotifyDataErrorInfo.

**Model Class**:
-	Quản lý dữ liệu của ứng dụng, bao gồm cả nghiệp vụ logic.
-	Không tác động đến View và ViewModel
-	Xác định ràng buộc dữ liệu đầu vào
-	Model thường kết hợp với Service hoặc Repository để đóng gói data access hoặc caching.
