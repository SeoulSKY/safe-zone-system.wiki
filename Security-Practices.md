**Security Practices**

<span style="text-decoration:underline;">CSRF Protection:</span>



* CSRF attacks use a user’s credentials to perform actions on the user’s behalf, this is an issue for users using a web browser to access the app
* using the Flask-WTF extension we can use CSRF protection. All that would be required on the server side is:

		from flask_wtf.csrf import CSRFProtect

		csrf = CSRFProtect(app)

		csrf.init_app(app)



* CSRF requires the app’s secret key to securely sign the token

		app.config.update(DEBUG=True, SECRET_KEY=”secret_ingredient”)



* when making a request from the front end, make sure to add the X-XSRFToken header. This 	example is in plain JavaScript but it should get the point across

	&lt;script type=”text/javascript>

	var csrf_token = “{{ csrf_token() }}”;

	$.ajaxSetup({

		beforeSend: function(xhr, settings) {

			if(!/^GET|HEAD|OPTIONS|TRACE)$/i.test(settings.type) && this.crossDomain) {

				xhr.setRequestHeader(“X-CSRFToken”, csrf_token);

				}

		}

	});

	&lt;/script>



* we can create an api endpoint to fetch the token if needed
* making sure to use the right type of requests (GET, POST, etc) also help with security
* docs for CSRF Protection: https://flask-wtf.readthedocs.io/en/0.15.x/csrf/

<span style="text-decoration:underline;">React-Native</span>

- if we are using deep linking (similar to web URLs), sensitive information should never be sent through them. They are not secure

<span style="text-decoration:underline;">Database</span>

- never have calls that accept raw SQL statements, this leaves vulnerabilities to SQL-injection attacks.

- ways to prevent accidentally allowing raw SQL statements:

    • Avoid using the Python filter() function, it accepts raw SQL as input

    • Use parameterized queries

- we can create tests to check if any API endpoints are vulnerable by attempting SQL injection on a test database

Sources:



* https://www.securecoding.com/blog/flask-security-best-practices/
* https://reactnative.dev/docs/security
* https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html#defense-option-1-prepared-statements-with-parameterized-queries
* [https://realpython.com/prevent-python-sql-injection/](https://realpython.com/prevent-python-sql-injection/)