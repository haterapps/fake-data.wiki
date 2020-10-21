## Fake Data Help Page


### Custom Codes

Fake Data extension allows using custom javascript code as generators, which means that there are no limits in terms of what format of data you want to insert in input fields. Or better said, the only limits are the browser's javascript limits.

It is good to mention that the code you enter is executed on the background page, and not in the DOM context. We'll get back to this in later examples.

<br />

#### Examples:
**Basic example of returning a static string:**

The most simple example, to get started, is to show you how to use custom javascript code to fill a particular input field with a static value.
```
var statement = 'I hate writing forms!';
return statement;
```
Now, when using Fake Data to fill an input field associated with the above Custom Code, it will insert **I hate writing forms!** as the value.

So you may have noticed that whatever you *return* from the Custom Code, it will be the value used to fill the input. That simple!

<br />

**Using fake random data inside Custom Code:**

In case you want to make use of the fake random data generator that the extension uses on the default generators, you can refer to the global variable **faker**. 

```
var randomName = faker.name.firstName();
var statement = randomName + ' hates you!';

return statement;
```
The above example will return sentences like in the following format:
```
Sandy hates you!
Marc hates you!
Charles hates you!
...
```

For a complete list of methods that you can use with the **faker** object, refer to [Marak's faker.js library](https://github.com/marak/Faker.js/).

<br />

**Executing functions on DOM context:**

Let's say that for whatever reason you want to execute the code on DOM's context and have access to all elements on the page. It's your lucky day because Fake Data can do that too.

You just need to return a function.

```
return function() {
	console.log('Hate!');
}
```

The above function that is returned will be executed on DOM context. You will be able to tell this because you will see the message **Hate!** in the console.

Note that only the returned function will be executed in the *front-end*, the rest of the code is still executed in the background page. Here is an example that shows how it works:

```
console.log('Hater'); // This will not be visible in the page console because it is executed on background

return function() {
	console.log('Apps'); // This message will be visible in the console
}
```

<br />

**Update input fields from returned functions:**

In the previous examples you saw how to return functions that can be executed on DOM context. But how can you update the targeted input field, I hear you ask.

Similar to first examples, you just return the data you want to use. Here is an example:
```
return function() {
	return 'Keep calm and hate everyone!';
}
```
In this scenario, the sentence **Keep calm and hate everyone!** will be inserted in the input field.

Another advantage of executing a function in DOM is that you have access to the actual input element that triggered the Generator. That element is passed as the first argument to the function.

```
return function(element) {
	element.style.backgroundColor = '#000000';
	element.style.color = '#FFFFFF';
	
	return 'I hate colors!';
}
```

The above example will not only set the value of the input field to **I hate colors!**, but it will also change it's background color  to black and text color to white.

<br />

**Passing other arguments to the functions:**

Having access to the targeted element is an advantage of executing the functions like this. A disadvantage is that you will not be able to use the **faker** object inside the returned functions. If you try to do that, it will throw an error saying that the variable is undefined.

But don't worry, I've got you covered! Instead of returning a function, you can return an array of elements in the following format:
* The first element in the array must be the the function that will be executed
* The following elements in the array will be passed as arguments to the function

```
return [
	function(element, name, job) { 
		return name + ' works as ' + job + '. What a loser!';
	},
	faker.name.firstName(),
	faker.name.jobTitle()
];
```

In the above example the object that is returned is an array with elements that are still executed on the background page and replaced with their returned values. So the final resulted data will be like this:
```
Reagan works as Legacy Research Technician. What a loser!
Kip works as Customer Directives Producer. What a loser!
Davion works as Dynamic Research Officer. What a loser!
...
```

Notice that the first argument that the function receives is still a reference to the DOM element that triggered the Generator. That didn't changed. The element is always the first argument, and the following arguments are the rest of the elements from the returned array.

<br />

**Returning other types of objects:**

In most of the cases you will want to return either strings, numbers, functions or arrays from the Custom Codes. However, if you return anything else, you should know that the objects will be passed from the background page to foreground by calling the .toString() method on them. There is no way to pass objects and keep them as objects.

<br />

### Update: 04 Apr. 2018 (>= v1.16.0)

**Reuse Generators inside other Generators**

Previously there was no easy way to reuse the return value of a Generator inside another one. Now you are able to call any Generator and receive its returned value. For example, if you want to get the returned value from the "phone" generator, you may call it like this:

```
fakeData.getGeneratorValue('phone');
```

If you want to pass extra data to the called Generator, you can use the second argument:
```
fakeData.getGeneratorValue('hate_number_generator', {min: 15, max: 25});
```

Inside **hate_number_generator** you will receive the passed argument inside the **fdata** variable. In case you don't pass anything, or you call the Generator in a non-programatic way (like when using it to fill a form input), **fdata** will be **null**.

To complete the example, this is how the **hate_number_generator** can look like:

```
var min = 1;
var max = 10;
if (fdata !== null) {
	min = fdata.min;
	max = fdata.max;
}
var random_number = Math.floor(Math.random() * (max - min + 1)) + min;
return random_number;
```

The above example will generate a random number between 1 and 10 when called directly, or between 15 and 25 if using the given example above.

**fakeData.getGeneratorValue(name [, data = null])** will return **null** if the Generator does not exist.

<br />

### Update: 24 Jun. 2018 (>= v2.0.0)


**Before / after callbacks**


Starting with version 2.0.0, if you are a Pro user, you will have access to a section where you can set up two callbacks for each Generator and each Field.

The first callback is executed **before** Fake Data inserts the value inside the input field, and the second one is executed **after** the insertion.

Both callbacks are executed on DOM context and not on the background service.

While none of the two callbacks can have any influence on the data that is actually inserted in the field, the **before** callback can return a Promise, which can delay the insertion and at the same time, the execution of the **after** callback.


Below is an example of how to delay the insertion of fake data inside the input field with 5 seconds:

```
return new Promise(function(resolve, reject) {
	setTimeout(function() {
		resolve();
	}, 5000);
});
```


<br />

### Update: 27 Jun. 2018 (>= v2.0.3)


**Custom Code Promises**

Starting with version 2.0.3 Custom Codes can return Promises, similar to **Before** callbacks described previously.

As you might already know, when you are using a Custom Code you can return a custom string that will be inserted in the input field. That's all nice and cool until you decide, for whatever reason, that you need to return a string that has been fetched through an AJAX request.
As you probably know, AJAX requests are asynchronous, which means that the Custom Code will not wait for them to finish. This is where Promises comes into play.

Let's take an example. Let's say you want to create a Generator that returns random numbers, but you want them to be as random as possible. The bad news is that any random number generated by JavaScript, or by your CPU in general, is not that random. Luckily, there are services like [random.org](https://www.random.org/) which are doing a better job at this. So we are going to use this service with the following Custom Code:

```
return new Promise(function(resolve) {
  var data = {
    'jsonrpc': '2.0',
    'method': 'generateIntegers',
    'params': {
      'apiKey': '00000000-0000-0000-0000-000000000000',
      'n': 1,
      'min': 100,
      'max': 999,
      'replacement': true,
    },
    'id': 2601
  };
  var xhr = new XMLHttpRequest();
  xhr.open('POST', 'https://api.random.org/json-rpc/1/invoke');
  xhr.setRequestHeader('Content-type', 'application/json; charset=utf-8');
  xhr.onreadystatechange = function() {
    if (xhr.readyState == 4) {
      var response = JSON.parse(xhr.responseText);
      resolve(response.result.random.data[0]);
    }
  }

  xhr.send(JSON.stringify(data));
});
```

So what are we doing here, you might ask. The first thing that you should notice is that the Custom Code returns a Promise. If you don't know, the syntax for creating a Promise is:
```
new Promise(function(resolve) { ... })
```

Inside the callback function we are doing an AJAX request to random.org API and we are requesting a random number between 100 and 999. When the request is complete (when ```xhr.readyState == 4```), we are using the **resolve** argument, which is a function, to tell the Promise that we have resolved it and it can return the result to Fake Data.

When you call the ```resolve()``` function, you should pass as an argument to it the string that you want to be inserted in the input field. In our case is the random number received from the API.

<br />

**DOM context vs background service**

The above example with the AJAX request is executed on the background service of the extension. You can also return a Promise that will be executed on the DOM context.

If you read this whole page, you know that in order to execute some code in the DOM context, you have to return a function. So that is what we are going to do. We return a function which in turn, will return the Promise. So let's adapt the above example and make it execute in DOM context:

```
return function() {
  return new Promise(function(resolve) {
    var data = {
      'jsonrpc': '2.0',
      'method': 'generateIntegers',
      'params': {
        'apiKey': '00000000-0000-0000-0000-000000000000',
        'n': 1,
        'min': 100,
        'max': 999,
        'replacement': true,
      },
      'id': 2601
    };
    var xhr = new XMLHttpRequest();
    xhr.open('POST', 'https://api.random.org/json-rpc/1/invoke');
    xhr.setRequestHeader('Content-type', 'application/json; charset=utf-8');
    xhr.onreadystatechange = function() {
      if (xhr.readyState == 4) {
        var response = JSON.parse(xhr.responseText);
        console.log(response);
        resolve(response.result.random.data[0]);
      }
    }

    xhr.send(JSON.stringify(data));
  });
}
```

The code is pretty much the same, but since we first return a function, Fake Data will execute its code inside DOM context and you can see the AJAX requests in the Network tab of the page that you are triggering it.

<br />

### Update: 09 Jul. 2018 (>= v2.1.0)


**Date & Time**

Starting with version 2.1.0, Fake Data has a new Generator for returning random dates. Of course this shouldn't be anything spectacular since you were able to generate such data using Custom Codes. But the real news here is that [Moment.js](https://momentjs.com/) library has been added to the extension.


This means that you can not only generate random dates, but also use them in any format you want. Like on the example below which will return the current date and time in a nice format:

```
return moment().format('LLLL'); // Wednesday, July 09, 2018 10:00 PM
```

<br />

### Update: 07 Apr. 2019 (>= v2.10.0)


**Getting Last Generated Value**

If you want to reuse the last generated value of a field, Fake Data has a dedicated function for that.

```
return fakeData.getLastGeneratedValue('email');
```

The above code will return the last generated email address. The function takes as argument the name of any Generator or Field.


<br />
---

<br />
<br />

So far this is everything that you need to know for now. Other features may come in the future.

Questions? Problems? Feel free to send an email to [frustrations@haterapps.com](mailto:frustrations@haterapps.com)

Did the extension resolved any of your frustration? Feel free to show your appreciation via PayPal.

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NPW7BB4DHQ3B6)