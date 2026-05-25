# An example
- Introduce about **Database System**.

- A database of university:
    - Student
    - Subject
    - Grade

    ![img](img/image.png)

- Database được tổ chức thành nhiều file:
    - STUDENT file.
    - COURSE file.
    - SECTION file (lưu từng lớp họp cụ thể trong 1 course).
    - GRADE_REPORT file.
    - PREREQUISITE file.

- **Record** ~ 1 line data.
- Mỗi **record** chứa nhiều **data elements(field, attibute, col)**.
- Mỗi **field** phải có **data type**.

![img](img/image1.png)

- **Relational Database**: các records trong nhiều file có mối quan hệ với nhau.

- A big database has **many relationships**.
    - **Ex:**
        - student ↔ course
        - course ↔ prerequisite
        - student ↔ grade

- **Database Manipulation**: thao tác với database (querying, updating).

- Query phải được viết chính xác bằng **query language** trước khi DSMS xử lý được.

- Quy trình **Database Design**:
    - Requirements Specification (Xác định system need, save, process?).
    - Conceptual Design (design logic at concept level).
    - Entity-Relationship Model (ER model).
    - Logical Design (convert ER model to table, schema, relation).
    - Physical Design.