Welcome to the ceiling_cat_on_rails wiki!

to test creating a user via the api:
curl\
-i \
-H "Accept: application/json" \
-H "Content-type: applicaiton/json" \
-X POST \
-d '{"<insert_key>":"<insert_value>"}' \
http://localhost:<insert_port_number>/users.json