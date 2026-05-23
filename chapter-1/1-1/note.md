# Chapter 1: Databases and Database Users

- Database rất đa dạng:
    - Image
    - Video
    - social graph
    - Livestream

- **Bigdata** và **NoSQL** xuất hiện để scale chúng. (***MongoDB, Cassandra, Hadoop***).

- Query Opt rất quan trọng với hàng tỷ data.

## Introduction

- (Nghĩa rộng) **Database** là 1 tập hợp của **related data**.
- (Nghĩa hẹp) **Database** đại diện cho 1 phần của **real world**.

    - Ex:
        - Hệ thống quản lý sinh viên -> mô tả trường học.
        - database ngân hàng -> mô tả hoạt động ngân hàng.
    - Khi miniworld **thay đổi** thì **database** cũng phải **thay đổi** theo.

- Database là tập dữ liệu có tính **logic** và có **ý nghĩa**.
    - Data liên kết logic với nhau.
    - Có mục đích rõ ràng.
    - Có ý nghĩa nhất định.

- Một đống dữ liệu **ngẫu nhiên** không thể được gọi là database.

- Database được tạo ra cho một **mục đích cụ thể**.

- Để database:
    - Chính xác (accurate)
    - Đáng tin cậy (reliable)
    - -> thì nó phải phản ánh đúng miniworld mà nó đại diện.
    - mọi thay đổi trong thế giới thực cần được cập nhật vào database càng sớm càng tốt.

- **Database Management System (DBMS)**: là một computerized system (hệ thống máy tính hóa) cho phép người dùng:
    - create database
    - quản lý database

- **DBMS** hỗ trợ các quá trình giữa nhiều **users** và **applications** khác nhau:
    - **defining**:
        - Xác định **data types, structure, constrains** của data sẽ save in database.
    - **constructing**: Là quá trình lưu dữ liệu vào storage medium (thiết bị lưu trữ) dưới sự điều khiển của DBMS.
    - **manipulating**:
        - querying database để lấy dữ liệu
        - updating database khi thế giới thực thay đổi
        - generating reports từ dữ liệu
    - **sharing databases**: Cho phép nhiều **users**, **programs** truy cập database cùng lúc.
