USE LibraryDB;
SELECT * FROM Books
WHERE AuthorID IN (
    SELECT AuthorID FROM Authors
    WHERE Country = 'India'
);
SELECT * FROM Members
WHERE MemberID IN (
    SELECT DISTINCT MemberID FROM Borrow
);
SELECT * FROM Books
WHERE BookID NOT IN (
    SELECT DISTINCT BookID FROM Borrow
);
SELECT * FROM Books
WHERE BookID = (
    SELECT BookID FROM Borrow
    ORDER BY BorrowDate DESC
    LIMIT 1
);
SELECT M.Name, M.Email
FROM Members M
WHERE (
    SELECT COUNT(*) FROM Borrow BR
    WHERE BR.MemberID = M.MemberID
) > 1;
SELECT Name FROM Authors
WHERE AuthorID IN (
    SELECT AuthorID
    FROM Books
    GROUP BY AuthorID
    HAVING COUNT(DISTINCT Genre) > 1
);
SELECT M.Name,
       (SELECT COUNT(*) FROM Borrow BR WHERE BR.MemberID = M.MemberID) AS TotalBorrowed
FROM Members M;
SELECT * FROM Books
WHERE PublishedYear = (
    SELECT MIN(PublishedYear) FROM Books
);
SELECT DISTINCT M.Name
FROM Members M
WHERE M.MemberID IN (
    SELECT BR.MemberID
    FROM Borrow BR
    JOIN Books B ON BR.BookID = B.BookID
    WHERE B.AuthorID = (
        SELECT AuthorID FROM Authors WHERE Name = 'J.K. Rowling'
    )
);
SELECT * FROM Books
WHERE PublishedYear > (
    SELECT AVG(PublishedYear) FROM Books
);
