To use this, you must install OpenSSL and Boost.  Below are the steps I have used to successfully install these dependencies:

`brew install openssl`

After this is done installing, it should list two commands that you need to execute that are identical or similar to these:

`export LDFLAGS="-L/usr/local/opt/openssl/lib"`

`export CPPFLAGS="-I/usr/local/opt/openssl/include"`

Now create a symlink:

`ln -s /usr/local/opt/openssl/include/openssl /usr/local/include`

Finally, install Boost:

`brew install boost`

After these dependencies are installed, you should be able to clone and build the project.