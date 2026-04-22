Thiếu hibernate.dialect lại khiến Hibernate không thể khởi động vì nếu không có 
hibernate.dialect thì Hibernate không biết generate SQL kiểu nào và sẽ crash

Thuộc tính giúp Hibernate tự động tạo bảng (medicines, prescriptions) từ Java Class: 
-hibernate.hbm2ddl.auto=update
