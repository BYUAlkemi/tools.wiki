First add the ssh server to your config to save some typing. There is a [snippet](https://github.com/BYUAlkemi/tools/blob/master/config/ssh-config) in the repo that you can append to your ssh config file.

The fastest way to access the cluster is using the socks proxy. Simply import the [config file](https://github.com/BYUAlkemi/tools/blob/master/config/proxy-config.fpx) and run `ssh -C -D 8157 rna`. Zeppelin will be available at rna.cs.byu.edu:8080, as well as allowing access to any other web interface you need to access.

If you don't want to deal with a full proxy, just run `ssh -L 8080:rna.cs.byu.edu:8081 rna` and connect to localhost:8080. This option is not ideal as it does not allow access to any other interfaces.