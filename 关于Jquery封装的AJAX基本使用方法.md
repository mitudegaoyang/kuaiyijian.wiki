`$.ajax({`                                        <br/>
	`type: 'GET',`                            <br/>
	url: '999.php',                          <br/>
	data: {uname:'Tom', age: 20},            <br/>
	beforeSend: function(){                  <br/>
		console.log('\nbefore send....');<br/>
		console.log(arguments);          <br/>
	},                                       <br/>
	success: function(){                     <br/>
		console.log('\nsuccess....');    <br/>
		console.log(arguments);          <br/>
	},                                       <br/>
	error: function(){                       <br/>
		console.log('\nerror....');      <br/>
		console.log(arguments);          <br/>
	},                                       <br/>
	complete: function(){                    <br/>
		console.log('\ncomplete....');   <br/>
		console.log(arguments);          <br/>
	}                                        <br/>
});`                                             <br/>