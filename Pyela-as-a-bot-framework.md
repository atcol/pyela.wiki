#Pyela As A Bot Framework

This page explains the `ConnectionManager` object hierarchy, and explains its use. You're advised to get the latest svn checkout from [here](http://code.google.com/p/pyela/source/checkout) to really understand what's going on.

##Introduction
Pyela started out as just `socket.socket` wrapper to EL in Python. It quickly grew to a mini project of hacking stuff together to work with the EL protocol. The connection manager API was then developed to handle the input from the EL server to prevent the `ELConnection` class from becoming bloated. From that, `MultiConnectionManager` was born.

A `ConnectionManager` is very simple. It defines two functions, one of which is its constructor:

class ConnectionManager(object):
	"""A manager for a Connection object."""

	def __init__(self, connection):
		self.connection = connection

	def process(self):
		"""Process the connection's input"""
		pass

The idea is that a `BaseConnection` is passed to the constructor, and the connection manager's `process` function handles the input from the connection and manages the outcome.

The `MultiConnectionManager` allows multiple instances (derivatives) of `BaseConnection` to be controlled and managed by one object, and left alone. Recent tests had upwards of 1000 simultaneous connections (bots) running through the manager with no issues whatsoever. It does so in under 170 lines of code. Good ole Python.

The connections that `MultiConnectionManager` deals with do not necessarily have to be `ELConnection` instances. Pyela has a strong OO approach which abstracts implementation-specific (think protocol) use and requirements. A connection could represent an interface to IRC, Jabber, etc. It doesn't matter what the protocol is, a `MultiConnectionManager` can use it.

##Using `MultiConnectionManager`
The best example of using the `MultiConnectionManager` is in main.py. This script reads the contents of all .ini files in the 'bots' directory and loads an `ELConnection` instance from it using `pyela.el.net.connections.get_elconnection_by_config` - a wrapper function for reading the required parameters from a Pyela ini configuration file.

`MultiConnectionManager`'s constructor takes a list of connection objects (derivatives of `BaseConnection`) and stores them internally. Once the `process` function is called, the manager will register them internally with a `select.poll` object. These connections are watched, via `poll`, for input and priority input. If any of the connections receives input, the connection manager calls `recv` (which returns a list of `Packet` instances) on the connection and processes it by passing the list to the connection's `process_packets` function. It's that simple.

If we look at main.py, we can see how we setup _n_ `ELConnection` objects, assign them a `PacketHandler` instance (which is given an `ELSession`, which represents username, password and various messages to use), then pass them to the `MultiConnectionManager` constructor.

	sys_cfg = ConfigParser.ConfigParser()# system-wide settings
	sys_cfg.read('system.ini')

	for file in os.listdir('./bots'):
		if file.endswith(".ini"):
			cfg = ConfigParser.ConfigParser()
			cfg.read("bots/%s" % file)
			con = get_elconnection_by_config(cfg)
			session = get_elsession_by_config(cfg)
			con.packet_handler = ELTestPacketHandler(session)
			connections.append(con)
	log.basicConfig(level=getattr(log, sys_cfg.get('logging', 'level').upper()), \
			format="%(asctime)s %(name)s %(levelname)s: %(message)s", \
			filename=sys_cfg.get('logging', 'filename'))
	elcm = MultiConnectionManager(connections)
	elcm.process()

As you can see, using the `MultiConnectionManager` is simple. Give it a list of `BaseConnection` derivatives, call `process()` and Bob's your uncle. 

##Processing Input
An instance of `BaseConnection` will have a default packet handler assigned. This is an instance of the base class `pyela.net.packethandlers.BasePacketHandler`. This class defines one usable function: `process_packets`. Given a list of `Packet` instances (for Eternal Lands and the `ELTestPacketHandler` example implementation, these are `ELPacket` instances), `process_packets` will act on the contents of the packets as it sees fit. Think of a `PacketHandler` implementation as the interface to the bot's functionality.

To assign a particular packet handler to a connection instance, do the following when constructing it:
    xcon = ELConnection(username, password, packet_handler=MyPacketHandler())

Alternatively, you can assign a packet handler instance at any time by doing:
    con.packet_handler = MyPacketHandler()

By default, the `ELConnection` class has its `packet_handler` assigned to `BasePacketHandler()` and provides no functionality whatsoever (the class's methods just `pass`). 

One of the aims of Pyela is to have various different `BasePacketHandler` implementations that provide various levels of functionality for an automated character. Using a string from the configuration ini file, the framework will instantiate the relevant `BasePacketHandler` derivative and assign it to the connection. This is a little way off at the moment, but it will be there.