# Common Gotchas

* Tell don't ask
* separation of concerns
* inappropriate intimacy 


# Notes

* VCR or webmock is overkill in this case - prefer stubbing out individual methods
* use inject where possible
* ensure that errors are checked by name in tests
* don't do anything more complex than specified in the spec
* text messages in wrapper class?
* move magic numbers to constant
* move rspec var declarations to lets