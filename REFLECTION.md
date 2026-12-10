# Reflection

## 1. The `[]` trap

If `indexOf` used `index[name]` instead of checking `count` first, typing a name that is not in the network would accidentally add that name to the hash table. The new name would get a value of 0, so the program could treat the unknown person like the first person in the network. It would also add a name even though that person was never actually created.

## 2. Two shortest paths

Kai and Nia have two shortest paths in the sample network:

Kai -> Jade -> Milo -> Nia

and

Kai -> Luz -> Milo -> Nia

Both paths are three friendships long. My program prints the path through Luz because `FRIENDS Kai Luz` appears after `FRIENDS Jade Kai`. Since new neighbors are added to the front of the list, BFS checks Luz before Jade. Once BFS reaches Milo through Luz, it keeps that path.

## 3. BFS or DFS

Degrees of separation uses BFS because it checks people based on how far away they are. It checks everyone one friendship away first, then everyone two friendships away, and so on. This guarantees that the first path it finds is the shortest one.

DFS could find a longer path first. For example, if A is connected to B and C, and B is connected to D, DFS might go from A to B to D before checking C. However, A and C are already directly connected, so that would not be the shortest path.

## 4. Big O

With V people and E friendships, one call to degrees of separation is O(V + E). BFS visits each person at most once and checks the friendships connected to each person.

Loading a network with P people and F friendships is O(P + F) on average because unordered map lookups usually take constant time. If every name went into the same bucket, each lookup could take O(P), making the worst-case loading time O(P + PF).

## 5. Double pointers

`adj` is a `Node<int>**`, which means it is an array of pointers. Each pointer starts a linked list of a person's friends. This is similar to `choices` from PA2 because both use a dynamically allocated array of pointers.

The difference is that `adj` stores the numbers of neighboring vertices, while `choices` stored scene information. The array is sized for the maximum number of people because every person needs a position, even if they do not have any friends. It is not based on the number of friendships because people and friendships are different parts of the graph.

## 6. My network

My network is based on characters from Naruto. The first group connects Naruto, Sasuke, Sakura, Kakashi, and several other Leaf Village characters. The second group connects characters such as Gaara, Temari, Kankuro, Jiraiya, and Tsunade.

Naruto and Choji are connected through a long chain of friendships, so they are more than four degrees apart. Kakashi is suggested as a friend for Naruto because Naruto is connected to both Sasuke and Sakura, and they are both connected to Kakashi. The friend-groups feature also showed that my network has two separate groups.

## Hash Report

### Sample network

```text
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3
```

### Naruto network

```text
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 0: # Sakura
Bucket 3: # Gaara
Bucket 4: # Tsunade
Bucket 5: # Shino
Bucket 6: # Choji
Bucket 7: # Hinata
Bucket 10: ## RockLee Jiraiya
Bucket 11: ## Neji Kankuro
Bucket 15: # Naruto
Bucket 18: ## Kakashi Shikamaru
Bucket 23: ## Kiba Ino
Bucket 26: # Temari
Bucket 27: # Sasuke
Longest chain: 2
```

### Rehashing experiment

I started with 17 names in my Naruto network. After adding 12 temporary names, there were 29 names, 29 buckets, and a load factor of 1. After adding one more name, there were 30 names, 59 buckets, and a load factor of 0.508475.

This happened because the hash table performed rehashing. It created more buckets and redistributed the names when the table became too full. The load factor decreased because the same names were spread across more buckets.