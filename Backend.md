Routes

# User

/register

wants : name (string), email (string), username (string), password (string)

/authenticate (basically login)

wants :   username (string), password (string)

returns : token + profile information

/profile 

wants : token

returns : account info


# Tasks

/createtask

wants : name, latitude, longitude, creator 

