TODO:
1) rewrite regexps /@ApelKun.../ to helper function, i.e. "readCommand" which will act like current regexps. 
2) @ApelKunBot should be rewritten as a constant, so we could change it at any time
3) Bot don't react to messages sent from iPhone skype client if it uses regexp mentioned below. It is needed to get log output from bot to understand what message line is sent
4) Log mentioned in p.3 should be implemented as logger instance which can be turned on/off by DEBUG option and also should be able to log remotely to firebase DB.
5) Perhaps it would be better rewrite existing code to ES6 or typescript. 