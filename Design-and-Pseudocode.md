
CLASS Person

    PRIVATE memberID
    PRIVATE name
    PRIVATE email

    CONSTRUCTOR Person(id, name, email)
        SET memberID = id
        SET this.name = name
        SET this.email = email
    END CONSTRUCTOR

    METHOD getID()
        RETURN memberID
    END METHOD

    METHOD getName()
        RETURN name
    END METHOD

    METHOD getEmail()
        RETURN email
    END METHOD

    METHOD displayRole()
        DISPLAY "General library user"
    END METHOD

END CLASS