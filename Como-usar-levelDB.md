➜  animate-chat-node git:(master) ✗ node
> var level = require('level')
undefined
> var db = level('./db')
undefined
> db.put('curso', 'io.js')
undefined
> db.get('curso', console.log)
undefined
> null 'io.js'

> db.createReadStream().on('data', console.log)
ReadStream {
  _readableState: 
   ReadableState {
     highWaterMark: 16,
     buffer: [],
     length: 0,
     pipes: null,
     pipesCount: 0,
     flowing: true,
     ended: false,
     endEmitted: false,
     reading: true,
     sync: false,
     needReadable: true,
     emittedReadable: false,
     readableListening: false,
     objectMode: true,
     defaultEncoding: 'utf8',
     ranOut: false,
     awaitDrain: 0,
     readingMore: false,
     decoder: null,
     encoding: null,
     resumeScheduled: true },
  readable: true,
  domain: 
   Domain {
     domain: null,
     _events: { error: [Function] },
     _eventsCount: 1,
     _maxListeners: undefined,
     members: [] },
  _events: { end: [Function], data: [Function] },
  _eventsCount: 2,
  _maxListeners: undefined,
  _iterator: 
   Iterator {
     db: LevelDOWN { location: './db', status: 'open', binding: Database {} },
     _ended: false,
     _nexting: true,
     binding: Iterator {},
     cache: null,
     finished: false,
     fastFuture: [Function] },
  _destroyed: false,
  _decoder: [Function] }
> { key: 'curso', value: 'io.js' }

> db.put('estudiante', 'jhon')
undefined
> db.createReadStream().on('data', console.log)
ReadStream {
  _readableState: 
   ReadableState {
     highWaterMark: 16,
     buffer: [],
     length: 0,
     pipes: null,
     pipesCount: 0,
     flowing: true,
     ended: false,
     endEmitted: false,
     reading: true,
     sync: false,
     needReadable: true,
     emittedReadable: false,
     readableListening: false,
     objectMode: true,
     defaultEncoding: 'utf8',
     ranOut: false,
     awaitDrain: 0,
     readingMore: false,
     decoder: null,
     encoding: null,
     resumeScheduled: true },
  readable: true,
  domain: 
   Domain {
     domain: null,
     _events: { error: [Function] },
     _eventsCount: 1,
     _maxListeners: undefined,
     members: [] },
  _events: { end: [Function], data: [Function] },
  _eventsCount: 2,
  _maxListeners: undefined,
  _iterator: 
   Iterator {
     db: LevelDOWN { location: './db', status: 'open', binding: Database {} },
     _ended: false,
     _nexting: true,
     binding: Iterator {},
     cache: null,
     finished: false,
     fastFuture: [Function] },
  _destroyed: false,
  _decoder: [Function] }
> { key: 'curso', value: 'io.js' }
{ key: 'estudiante', value: 'jhon' }