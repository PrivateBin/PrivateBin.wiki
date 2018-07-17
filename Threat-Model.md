PrivateBin uses encryption to hide content stored by users on a server from the server administrator. This serves to protect the administrator from certain jurisdictions requirements to review stored content. The administrator should have plausible deny-ability of any content stored and would just remove it once made aware of illegal or otherwise inappropriate content.

Users are provided a service which lets them share content with less worry about content filtering, but still have to fully trust the administrator not to manipulate data, inject malicious code or exposing meta data about their activities to third parties.

## Use scenarios

The following scenarios are considered relevant to this threat model:
- installation of PrivateBin
- paste creation
- viewing a paste
- adding comments to a discussion
- deleting a paste
- using PrivateBin on a mobile device or a desktop operating system
- using a command line client with a PrivateBin server

### User types

We assume the following user types to use the software:
- administrators with access to a PHP based hosting environment (with or without HTTPS setup)
- anonymous users with internet access and a web browser or a command line client
- server operators that run PHP based hosting environments

## External dependencies

These are the external dependencies that PrivateBin needs to function:
- JavaScript capable web browser or command line client
- PHP >= 5.4 with GD and mcrypt or PHP >= 7.0 with GD
- web server with PHP and ideally TLS support and configured certificate
- writeable data directory and temporary folder (for PHP and web server)
- (optional) database with matching PHP module installed

## Security Assumptions

Based on the above use of the software and the dependencies, the following assumptions have to fulfilled to provide a secure operation:

### Server

- the server is set up with at least one of PHPs supported sources of randomness for the server salt generation
- neither the server nor the administrator knows the key or content of a paste created by a user
- the web server may be configured to log users IP addresses, timestamps of the visits, request durations and other meta data
- neither the administrator, the server or a third party changes the JavaScript of PrivateBin
- the filesystem and database store data reliably, un-manipulated and allow access only to PrivateBin's PHP process and the administrator, in particular the data folder may not be accessible by a user via the web server
- neither the web server, PHP or the database run as root or other administrative user account
- the web server, PHP, database and underlying operating system and hardware don't have any know security issues

### Client

- the user can trust the admin and the server operators
- the environment of the web browser or command line client is not compromised
- the user keeps the key and optional password of the paste confidential
- only the intended audience gets hold of the key and optional password and accesses the paste during its lifetime
- the user isn't targeted by an entity able to adjust or inject JavaScript on the fly
- the user doesn't mind meta data leakage, especially but not limited to:
  - which IP created a paste and when
  - which IP viewed a paste and when
- the web browser doesn't store form contents or cache or screenshot pages containing any decrypted content

### Development

- the SJCL library and the Webcrypto API implementation of the browser don't have any security flaws (that we know of)
- the cryptographic libraries are used correctly

## External Security Notes

Informations for administrators on securing a PrivateBin installation are provided in the [installation instructions](https://github.com/PrivateBin/PrivateBin/blob/master/INSTALL.md#hardening-and-security).

The users are informed in the [main project description about limitations](https://github.com/PrivateBin/PrivateBin/blob/master/README.md#what-it-doesnt-provide) of the software. They shouldn't use it in life or death scenarios or when their internet access is under surveillance.

## Data Flow Diagrams

### High Level Data Flow

![PrivateBin High Level Data Flow Diagram](https://raw.githubusercontent.com/PrivateBin/assets/master/data%20flow%20diagrams/High%20Level%20Data%20Flow%20Diagram.png)

### Level-0 Data Flow

![PrivateBin Level-0 Data Flow Diagram](https://raw.githubusercontent.com/PrivateBin/assets/master/data%20flow%20diagrams/Level-0%20Data%20Flow%20Diagram.png)

### Level-1 Model Data Flow

![PrivateBin Level-1 Model Data Flow Diagram](https://raw.githubusercontent.com/PrivateBin/assets/master/data%20flow%20diagrams/Level-1%20Model%20Data%20Flow%20Diagram.png)
