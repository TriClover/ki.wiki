The main idea behind our authentication system is to handle everything upfront, not using any redirects and not leaving anything to become effective upon the next http request. This simplifies debugging, provides a better user experience, and avoids any obfuscation of the real complexity of the system.
## Features:
* Anything affecting security or usability, such as timeouts, is as much as possible handled in the framework rather than relying on sane behavior of underlying systems.
* In keeping things are RESTful as possible, all data with a bigger scope than a request is stored in the database, the built in PHP session system is not used.
* OWASP guidelines are followed wherever possible, with the notable exception of not being "secure by default" in cases where that would contradict the unintrusive nature of the framework.
* Any request where  avalid user login is not active shall have an anonymous session instead, barring database errors, or the requestor's IP being blocked in the session system.
* Configurable session timeouts, both idle and absolute, configurable separately for whether "remember me" was checked on login. Anonymous sessions have "remember" enabled.
* Enabling "remember me" on login does not change anything about the nature of the session, only which timeout values are used.
* Usernames with too many (limit configurable) recent failed login attempts can not be used for login. The same error is shown regardless of if the username corresponds to a real account.
* IPs which have recently submitted at least one failed login attempt for too many separate usernames and/or at least one failed session attachment attempt for too many separate session IDs (combined limit configurable) will not be able to have a session or login at all.
* Configurable "session reissue timeout" where the ID of a session changes periodically over the lifetime of the session.
* When a user log in, their existing anonymous session if any is maintained and has their user added to it, and the session ID changes.
* Any session level data in the database should be attached by cascading foreign key to the sessions table so they will tolerate changes in the ID of existing sessions.
* Accounts can be manually disabled wherein login is not allowed and the user is told why, but only if they would otherwise have successfully logged in.
* Login from multiple locations is allowed; applications should use DataTable to provide a way for users to manage all sessions for their account.
* Logout feature is provided for logged in users; terminates the session and they immediately get a new anonymous session.

## Pseudocode:
	$cookieParams = NULL
	if(sid provided)
	{
		if(ip not blocked)
		{
			if(sid valid)
			{
				if(idle/abs timeout reached)
				{
					delete session
				}else{
					if(session contains user)
					{
						update user last active
						load user
					}
					if(user loaded and user disabled)
					{
						unload user
						delete session
					}else{
						if(last_sid_reissue too old)
						{
							update session last active and reissue sid (incl. hooks for sid updating)
						}else{
							update session last active
						}
						load session
						$cookieParams = current sid, new expiry
					}
				}
			}else{
				if(sid was not found but query was successful)
				{
					log bad session attempt
				}
			}
		}
	}
	
	if(user/pass provided and GIVEN user not already loaded)
	{
		if(different user loaded)
		{
			delete and unload session
			unload user
		}
		
		if(ip blocked or bad logins for this username within window exceed max)
		{
			display error
		}else{
			if(user+pass valid)
			{
				if(account disabled)
				{
					display an error
				}else{
					update user last active and reset failed login count
					load user
					if(session loaded)
					{
						update session with new user
						reissue sid (incl. hooks for sid updating)
						reload session
						$cookieParams = new sid, new expiry
					}
				}
			}else{
				display error
				log bad login attempt
			}
		}
	}
	
	if(we just logged a bad login or session attempt)
	{
		if(number of accounts with bad login from this ip within window exceeds max)
		{
			block the ip
			if it was a user login attempt, display an error
		}
	}
	
	if(logout selected and session loaded)
	{
		delete and unload session
		unload user if any
	}
	
	if(session not loaded and IP not blocked)
	{
		add new session to database (connect to current loaded user; anonymous if user not loaded)
		load session
		$cookieParams = new session id/expiry
	}
	
	if(user loaded)
	{
		load user's permissions
	}
	
	if(session loaded and $cookieParams set)
	{
		send cookie
	}
	