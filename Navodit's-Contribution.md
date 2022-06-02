# Typing Speed Game 

```
const texts = ["public class Main {\n\tpublic static void main(String[] args) {\n\t\tSystem.out.println('Hello World');\n\t}\n}",
        "System.out.println('Hello World!');",
        "if (20 > 18) {\n\tSystem.out.println('20 is greater than 18');\n}",
        "for (int i = 0; i < 5; i++) {\n\tSystem.out.println(i);\n}"];

    const typingDiv = document.getElementById("typing")

    const randomNumber = Math.floor(Math.random() * texts.length);
    const text = texts[randomNumber]
    // const html = document.getElementById("html")
    // const text = html.textContent

    const characters = text.split('').map((char => {
        const span = document.createElement("span");
        span.innerText = char;
        typingDiv.appendChild(span);
        return span;
    }))

    let cursorIndex = 0;
    let  cursorCharacter = characters[cursorIndex];
    cursorCharacter.classList.add('cursor');

    let startTime = null;
    let endTime = null;

   document.addEventListener('keydown', ({key}) => {
        console.log(key);
        if(!startTime){
            startTime = new Date();
        }
       if (key === 'Enter') {
           cursorCharacter = characters[cursorIndex += 1];
       }
       if (key === 'Tab') {
           cursorCharacter.classList.remove('cursor');
           cursorCharacter = characters[cursorIndex += 1];
       }
        else if(key === cursorCharacter.innerText){  //
            cursorCharacter.classList.remove('cursor');
            cursorCharacter.classList.add("done");
            cursorCharacter = characters[++cursorIndex];

        }
        if(cursorIndex >= characters.length){
            endTime = new Date();
            const delta = endTime - startTime;
            const seconds = delta / 1000;
            const numberOfWords = text.split(" ").length;
            const wps = numberOfWords / seconds;
            const wpm = wps * 60.0;
            document.getElementById('stats').innerText = `wpm = ${wpm}`
            //display wpm
            document.removeEventListener("keydown", keyListener);
            return;
        }
        cursorCharacter.classList.add("cursor");
    })
```


* Loads code in form of a string
* Split it into characters and puts them in a list
* Starts timer when the first correct letter is typed
* Stops timer when the end of the list is reached. 
* Can be improved by adding accuracy, better css and random code strings. 



# Teacher DB

``` java
/*
 * database.java is used for accessing and storing the connection to 
 * local database using java.sql (sqlite3)
 * this file does not handle api 
 */

package com.nitrocode.db;

import java.sql.Connection;
import java.sql.Statement;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.ResultSet;

import java.io.File;

import com.nitrocode.db.DBExpection;
import com.nitrocode.db.Hashing;

public class Database {

	private static final String parentDir = "databases";
	private static final String dbName = "nitrocode.db";
	private static final String databasePath = parentDir + File.separator + dbName;

	public static Connection conn;

	public static void init() {
		boolean db_exists = new File(databasePath).isFile();

		// register the driver
		try {
			String sDriverName = "org.sqlite.JDBC";
			Class.forName(sDriverName);
		} catch(ClassNotFoundException e) {
			System.out.println("Error: " + e.getMessage());
		}

		String sJdbc = "jdbc:sqlite";
		String sDbUrl = sJdbc + ":" + databasePath;

		// create parent directory if it doesn't exist
		File parentDirFile = new File(parentDir);
		if(!parentDirFile.exists()) {
			parentDirFile.mkdir();
		}

		// create a database connection
		try {
			conn = DriverManager.getConnection(sDbUrl);
		} catch (Exception e) {
			//TODO: handle exception
		}

		// check if database exists
		// if exists then do not initialize new table
		// if not then create new table with unique ID, name, and password
		if (!db_exists) {
			try {
				Statement stmt = conn.createStatement();
				// create a table in sqlite database with unique ID, unique username, a role, a nickname, and a password 
				stmt.executeUpdate(
				  "CREATE TABLE user_profiles ("
				+ "		id INTEGER PRIMARY KEY AUTOINCREMENT,"
				+ "		username TEXT,"
				+ "		role TEXT,"
				+ "		nickname TEXT,"
				+ "		password TEXT"
				+ ");");
						stmt.close();
				  stmt.executeUpdate(
				 "CREATE TABLE notes ("
						  + "		id INTEGER PRIMARY KEY AUTOINCREMENT,"
						  + "		username TEXT,"
						  + "		note TEXT,"
						  + ");"
				+ "CREATE TABLE assignments ("
						  + "		username TEXT,"
						  + "		assignment TEXT"
						  + ");");

				stmt.close();
//

//				stmt = conn.createStatement();
				// create a table in sqlite database with unique ID, unique username, a role, a nickname, and a password
//				stmt.executeUpdate(
//						);
////				stmt.close();
//
//				// Teacher table
////				stmt = conn.createStatement();
//				// create a table in sqlite database with unique ID, unique username, a role, a nickname, and a password
//				stmt.executeUpdate(
//						);
				stmt.close();


				// create one admin
				addUser(
						"admin",
						"admin",
						"admin", // only 2 types of roles can exist: admin and user
						"admin"
				);
			} catch (SQLException e) {
				System.err.println("Error creating table: " + e.getMessage());
			} catch (DBExpection e) {
				System.err.println("Error when adding default admin: " + e.getMessage());
			}
		}
	}

		// potentially vunleriable to sql injection attack
	public static String get(String table, String username, String column) throws DBExpection {
		String query = "SELECT " + column + " FROM " + table 
						+ " WHERE username = '" + username + "';";

		String result = "";
		try {	
			Statement stmt = conn.createStatement();
			ResultSet rs = stmt.executeQuery(query);
			if (rs.next()) {
				result = rs.getString(column);
			}
			stmt.close();
		} catch (SQLException e) {
			throw new DBExpection("Error getting data: " + e.getMessage());
		}

		return result;
	}

	public static void addUser(String username, 
								String password, 
								String role, 
								String nickname) 
								throws DBExpection {
		String query = "INSERT INTO user_profiles" 
							+ "(username, password, role, nickname)"
							+ "VALUES ('" 
								+ username + "', '" 
								+ Hashing.getHash(password) + "', '" 
								+ role + "', '" 
								+ nickname 
							+ "');";

		try {
            // check user already exists
			if(get("user_profiles", username, "username").isEmpty()) {
				Statement stmt = conn.createStatement();
				stmt.executeUpdate(query);
				stmt.close();
			} else {
				throw new DBExpection("Error adding user: " + username + " already exists");
			}

//			Statement stmt = conn.createStatement();
//			stmt.executeUpdate(query);
//			stmt.close();
		} catch (SQLException e) {
			throw new DBExpection("Error adding user: " + e.getMessage());
		}
	}

	public static void setUserPassword(String username, String password) throws DBExpection {
		String query = "UPDATE user_profiles SET password = '" 
							+ Hashing.getHash(password)
							+ "' WHERE username = '" + username + "';";

		try {
			Statement stmt = conn.createStatement();
			stmt.executeUpdate(query);
			stmt.close();
		} catch(SQLException e) {
			throw new DBExpection("Error setting password: " + e.getMessage());
		}
	}

	public static void addAssignment(String username,
							   String title,
							   String text)
			throws DBExpection {
		String query = "INSERT INTO user_profiles"
				+ "(username, title, assignment)"
				+ "VALUES ('"
				+ username + "', '"
				+ title + "', '"
				+ text
				+ "');";

		try {
			// check assignment already exists
			if(get("assignments", title, "assignment").isEmpty()) {
				// add assignment
				Statement stmt = conn.createStatement();
				stmt.executeUpdate(query);
				stmt.close();
			} else {
				throw new DBExpection("Error adding assignment: " + title + " already exists");
			}

		} catch (SQLException e) {
			throw new DBExpection("Error adding user: " + e.getMessage());
		}
	}

	public static void runTests() {
		init();
	}
}
```

* Create DB in a specified directory.
* Make a connection with db
* If db exists, fill the db file with a table.
* Create two tables with different purposes
* Make get and set methods




