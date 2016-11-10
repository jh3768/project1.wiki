# Table Schema Change
## global change(for every table)
id(varchar(30)) -> id(text) since here we use uuid4 whose length is greater than 30
## ad_car 
availability(text) -> available(boolean): whether this car is available now
## users
add attribute password(text)
## transaction
drop attribute return_date(text)

add attribute accept(boolean): whether owner has accepted renter's request

add attribute finish(boolean): whether this transaction is finished(i.e., owner confirms the renter has returned his car)

# Hierarchy of this web app
1. signup.html/signin.html: page where user try to signup/signin

2. user.html: home page where user successfully login. Users can click a link which redirect them to user profile page. There're many car ads in this page each of which contains a link which can redirect to a specific car ad page(ad_car.html)

3. user_profile.html: user profile page. There're basically 4 links in this page which redirect users to "user ad car page", "user transaction page", "user bookmark page" and "user comment page". Users can also modify their information in this page.

4. user_ad_car.html: only shows car ad current user owns. Users can post and delete car ads in this page

5. ad_car.html: a specific car ad page where uses can rent and bookmark car ads

6. user_bookmark.html: user bookmark page where uses can see car ads bookmarked by them. Users can unbookmark car ads in this page

7. user_transaction.html: user transaction page where owners can accept renter's request, confirm the transaction has ended and renters can rate owners with reviews.

8. user_comment.html: user comment page where uses can see reviews they write and reviews made by others on them.

# Note
1. Renters can only rent cars which is currently available

2. In user transaction page, for owners, "finish button" only shows when the owner has accepted the request, for renters, "rate button" only shows when "finish is true"(i.e., the transaction is ended)