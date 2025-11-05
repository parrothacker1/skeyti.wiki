# Design

Here I document all my ideas, the initial idea, what all changed, why I changed them and etc etc. If you read this (thanks for taking that much time out of your busy schedule and doing this) and if you have some doubts, or maybe if you find that I am wrong, please do point it out so I can be a better self after reading and understanding your doubt or pointer.

(Did you know that Elon Musk changed something in his spaceship... yeah not a spaceship guy so dont know exactly what it was... after an interviewer asked him a doubt ?. Yeah this is real, so your questions do have strength to either fry my brain or make this world a better place) just reach out to me on [LinkedIn](https://linkedin.com/in/parrothacker1) or [Telegram](https://t.me/parrothacker1) or [Whatsapp](https://www.google.com/search?q=https://you-dont-know-my-number-bro) if you know my number.

Anyways I am ending the intro to this doc with this.
:)

## Contents

* How did I decide the routing and stuff

-----

## How did I decide the routing and stuff

So the router. The main part of a HTTP server. So for those who don't know if your slows down, it will take eons (well at least from a nano sec POV) to find the right handler. So people who develop this usually put a bit focus in this part.

Now you can do this a lot of ways.

1. One is using **`map`** (like some famous person said, if you don't understand it, slap a map on it) and just searching using your endpoint as the key to find the handler (well there are some limitations, like what if you have a dynamic route like `/:id` or something but all of this is solvable by burning some brain GPU).
2. Then there's a **`linkedlist`** or normal **`array`** (now this is kind of a solution but I will explain later why I didn't select it).
3. And then there's one famous thing called a **Radix Trie**.

So now let's get started.

### The Problem: Why Not a Simple `array`?

So **first an array**, it makes life easier but where's the fun in easy way. So one thing you notice in many routers is that:

> **You cannot add a router after you initialize the app.**

This design is good, but if I have some sort of logic to add a handler in middle of deployment, most routers won't allow me. So array is not an option if I want to add a route in middle when the app has started.

-----

### The Contender: Why Not a `linkedlist`?

So let's a use a **`linkedlist`** right parrot ?. NO.

A linked list is the **worst thing you can use**. Yes now you have a indefinitely growing array and I can add a route at any point of time I like. But what about the time complexity (yeah outside your DSA curriculum it is used). It's **O(n)**. That means to find the handler matching your endpoint, we will have to traverse the entire list.

Now I don't know about you but I am not ready to sit there and wait for eons for my server to figure out that the handler for that endpoint doesn't even exist in the first place.

-----

### The Solution: The Radix Trie

So that brings down us to the last design called the **Radix Trie**. Now this is the solution here. So what this makes is a tree of handlers with the routing paths(I'm not explaining what a Tree is. Please ask GPT or Claude or whatever).

So let me explain how it handles stuff(this is very basic have GPT explain it more for you). So let's assume you have 3 routes, `/bar`, `/foo`, `/baz`. So this builds a tree with 3 leaf nodes `/bar handler`, `/foo handler` and the `/baz handler`.

And when you receive a request with endpoint as `/baz`. It will start comparing each letter with the nodes on the tree. So first it eliminates `/foo` because the first letter in `baz` is `b` and since `foo` has `f`, that is removed. And like that it will keep eliminating until it finds that single node.

Now parrot what if I had 2 handlers attached to `/foo`: `/foo/one` and `/foo/second`??. Then what Radix trie will do is it will select `foo` as the root node (now as we can see `bar` and `baz` will be eliminated since the first letter is not the same. And we are left with a single node, so we don't even have to go through the entire word to pinpoint that node.. ikrr it's soo cool). And then it will start eliminating each until it finds that single node that is correct.

Now Radix trie is very famous, you find this in your search engines, your keyboard recommendations(some I guess), and your online dictionary system. Now what if I have a dynamic route, I will consider that as a last option if none of my nodes matches.

Now this is more interesting because if I give something like `/non-existent`, checking the first `n` I can find out that no routes exist in my previous example and return a 404 ASAP.

> **How COOL IS THAT ???**

And this also solves one more issue. The router mismatch issue. SO some routers. They forget about the ordering of dynamic and static handlers and then what happens is... if I have this route `/foo/:some` at first and then `/foo/bar` as the next. The `/foo/bar` will never get triggered because `/:some` will handle it. So my plan kind of solves that too.

-----

### The "Big-Ass Tree" and The Dynamic Routing Problem

Then comes the big issue. I started thinking of having a big routing tree with all the nodes... But I ran into a big issue (and here comes my AI buddy to stress test it virtually with me):

> **How will I add routes to it dynamically?**

Now again if you are a person who doesn't care about performance, this is just useless content for you. But for me, I wish that was the case. Anyways.

So again back to the idea: A big aah tree. Now the issue is **locking**. If I use locking here, it will stop all the requests who just want to find their handler while my C++ code is trying to find which node to make changes to add this new handler.

> **This is like stopping the entire world to take that penny from the ground that fallen off your pocket.**

And I know senior devs who are reading ( I wonder if they even have time to read this .. lol) are screaming at me.

### Exploring the (Unsatisfying) Standard Solutions

I went through a few ideas:

1. **Buffering:** I thought of buffering the requests and have a big pause and write all these together but again here my instincts compelled me not to stop.
2. **`std::shared_mutex` (Read-Write Lock):** Then I turned to Gemini. It recommended me shared lock. Not bad. And in fact a wildly adopted solution. And this is a solution most people would turn to (including me after a few days). But no... my instincts kept telling me there is a better way.
3. **RCU (Read-Copy-Update):** Then I had a very ~fun~ convo and it recommended me RCU. Now for those peeps who are not a fan of abbreviations, it's Read-Copy-Update. So I would deep clone the *entire* tree, make the changes, and replace the old trie with this new one. Now that is also a good way. But no... again my instincts told me there is a better way.

And then we were kind of stuck on this for some time.

### The Breakthrough: Router Composition

Then I had it... the breakthrough sitting in my math class (sir teaching what is Chromatic polynomial).

> **Why can't my routers themselves maintain the tree?**

I am from a go-gin background guy. And I have defined my routers using a new router object that is attached to the main `/` router.

**That solves *everything*.** Locking the tree, replacing the tree, and all the issues related to it. Now let me explain how.

---

So our issue was the main router table gets locked when I have to write something, so the subsequent read requests will have to wait... And RCU felt like... too much memory used.

But now, since **each router is maintaining their own router table**:

1. If my read request comes and it's for *another* router, I don't have to worry about the locking or anything... **it can function normally** while my another router is under construction.
2. If some reqs come [for the locked router], they will wait for some time... but **it's not as bad as locking the *entire* tree**.

And in fact, here both `shared_mutex` and `RCU` feel fine.

* **`shared_mutex` is fine** because it's just one branch of the tree; you don't have to worry about the time that much because it becomes easier to pinpoint where to make the change and easy to update the table.
* **RCU is fine here also** because the memory used will stay **very minimal** since it's just one branch that is getting copied, not the entire tree.

And then I soo enthusiastically went upto Gemini and told it. And it responded to me with a name.

***Router Composition*** is what it's called apparently. And then it also agreed it solves my problem.
And then we parted ways saying I will code, but gonna do this later.

> **TLDR: I found out that Radix Trie is soo cool just reinvented Router Composition by myself.**