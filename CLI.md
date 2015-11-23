If you run the CLI without any command-line parameters then it should print help. For the [3.1.0](https://github.com/rsandila/traffic3/releases/tag/3.1.0) release it should look something like this.

    usage: ./bin/64bit/Debug/traffic3 --mode=string --port=unsigned int [options] ... 
    options:
      -o, --mode         Mode [server|client] (string)
      -r, --protocol     Protocol [tcp4|udp4|tcp6|udp6] (string [=tcp4])
      -t, --type         ContentManager type [randomtext|randombinary|fixed|echo] (string [=randomtext])
      -p, --port         Port to connect to or listen on (unsigned int)
      -m, --min          Minimum value to configure contentmanager with (unsigned int [=100])
      -a, --max          Maximum value to configure contentmanager with (unsigned int [=100000])
      -h, --host         Host to connect to (string [=127.0.0.1])
      -c, --count        Number of clients to use (unsigned int [=1])
      -i, --interface    Interface IP to listen on (string [=0.0.0.0])
      -?, --help         print this message

In a network architecture you generally have 1 or more clients communicating with one server. Traffic3 follows the same pattern. You have to start one instance of the CLI as server and then one or more instances of the client on the other side of the firewall/router that you are testing. The purpose of the `-o` or `--mode` switch is to select client or server mode.

The `-r` or `--protocol` switch selects the protocol. The choices are
* UDP4
* UDP6
* TCP4
* TCP6

For TCP the server will create one thread per client connection. For UDP the server will only create one thread independent of the number of clients.

The `-t` or `--type` switch is used to select the type of data to be generated. For more information refer to [Content-Managers](Content-Managers).