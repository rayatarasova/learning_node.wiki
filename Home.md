var event = require('events').EventEmitter;
var logger = new event();
var users = [], msgs =[];
logger.on('login', function(name){
	console.log('New user: ', name);
	users.push(name);
});

logger.on('messages', function(msg){
	console.log('New msgs: ', msg);
	msgs.push(msg);
});

logger.on('getUsers', function(){
	console.log('......\n....Users:\n....');
	console.log(users.join('\n'));
});

logger.on('getMsgs', function(){
	console.log('......\n....Messages:\n....');
	console.log(msgs.join('\n'));
});

logger.emit('login', 'John');
logger.emit('messages', 'Hello from John');
logger.emit('login', 'Mike');
logger.emit('messages', 'Hello from Mike');
logger.emit('getUsers');
logger.emit('getMsgs');
