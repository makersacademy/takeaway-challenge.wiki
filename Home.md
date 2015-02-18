# Common Gotchas

* Tell don't ask
* separation of concerns
* inappropriate intimacy 


# Notes

**code**

* use inject where possible
* don't do anything more complex than specified in the spec
* text messages in wrapper class?
* move magic numbers to constant
* prefer attr_reader over attr_accessor

**tests**

* move rspec var declarations to lets
* ensure each test has an expect
* ensure that errors are checked by name in tests
* VCR or webmock is overkill in this challenge - prefer stubbing out individual methods