CLASS Person

    PRIVATE name
    PRIVATE email

    CONSTRUCTOR Person(name, email)
        SET this.name = name
        SET this.email = email
    END CONSTRUCTOR

    METHOD displayInformation()
        DISPLAY "Name: " + name
        DISPLAY "Email: " + email
    END METHOD

END CLASS
CLASS Member INHERITS Person

    PRIVATE memberID
    PRIVATE borrowedBooks

    CONSTRUCTOR Member(memberID, name, email)
        CALL Person(name, email)
        SET this.memberID = memberID
        SET borrowedBooks = 0
    END CONSTRUCTOR

    METHOD borrowBook(book)

        IF book.getStatus() IS NOT "Available" THEN
            DISPLAY "Book is not available."
            RETURN
        END IF

        IF borrowedBooks >= 5 THEN
            DISPLAY "Borrowing limit reached."
            RETURN
        END IF

        SET book status TO "Borrowed"
        INCREMENT borrowedBooks BY 1

        DISPLAY "Book borrowed successfully."

    END METHOD

    METHOD returnBook(book)

        IF book.getStatus() IS "Borrowed" THEN
            SET book status TO "Available"
            DECREMENT borrowedBooks BY 1
            DISPLAY "Book returned successfully."
        ELSE
            DISPLAY "This book cannot be returned."
        END IF

    END METHOD

    METHOD displayInformation()
        DISPLAY "Member ID: " + memberID
        DISPLAY "Name: " + name
        DISPLAY "Email: " + email
        DISPLAY "Books borrowed: " + borrowedBooks
    END METHOD

END CLASS

CLASS Librarian INHERITS Person

    PRIVATE staffID
    PRIVATE department

    CONSTRUCTOR Librarian(staffID, name, email, department)
        CALL Person(name, email)
        SET this.staffID = staffID
        SET this.department = department
    END CONSTRUCTOR

    METHOD addBook(book)
        DISPLAY "Book added: " + book.getTitle()
    END METHOD

    METHOD displayInformation()
        DISPLAY "Staff ID: " + staffID
        DISPLAY "Name: " + name
        DISPLAY "Department: " + department
    END METHOD

END CLASS