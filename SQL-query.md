SELECT A.id, A.userid, A.boardid, A.comment, A.commentid, A.createdAt, B.subject, C.Content
FROM PointUp AS A
JOIN Board AS B
ON A.boardid = B.id
LEFT JOIN Comment AS C
ON A.commentid = C.id
WHERE A.userid = id값 들어갈 곳