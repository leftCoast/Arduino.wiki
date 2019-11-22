## lists 

## Abstract:  
Dynamic lists of things that grow and shrink as necessary. The fundamental base of so much in computing are lists of some sort.

In the lists library we have here we have two different types of lists. A linked list object with an associated header object to manage it. And, we have a double linked list object that can pretty much self manage. Along with these there is also are stack and queue classes made from these primary classes for you to use. 

## linkListObj:
### Constructor:

`
linkListObj(void);  
`  
No parameters, gives back a linkListObj with a pointer set to NULL. When in a list, this pointer contains the address of the next node in the list.  


### Other methods:

`
void linkAfter(linkListObj* present);
`  
Given a pointer to a link list object, link yourself into a list after this object.

`
void linkToEnd(linkListObj* present);
`  
Given any link in a list of link list objects, walk the list to the end. Then, link yourself into the list after the last link list object of this list.

`
linkListObj* getNext(void);
`  
Return the value of your link list "next" pointer.

`
void setNext(linkListObj* ptr);
`  
Set the value of your link list "next" pointer.

`
void deleteTail(void);
`  
Call delete on every link list object that is linked to the current link list object's "next" list pointer. Effectively deleting everything beyond yourself on the list. But not yourself.

`
bool isGreaterThan(linkListObj* compObj);
`  
This method is intended to be inherited and filled in by the user. It needs to be able to return if the current link list object should be considered greater than the passed in link list object.

`
bool isLessThan(linkListObj* compObj);
`  
This method is intended to be inherited and filled in by the user. It needs to be able to return if the current link list object should be considered less than the passed in link list object.


## linkList:
### Constructor:

`
linkList(void);  
`  
No parameters. Gives back a link list manager object. Remember, link lists can't really manage themselves. Why? Because they only can "see" what they are linked to, by their "next" pointers. They have no way to know what is linked to them by other link list object's "next" pointers. In other words; I can see the list below me that I"m pointing at. I can't see the list above me that is pointing at me.


### Other methods:

`
virtual void addToTop(linkListObj* newObj);
`  
Given a pointer to a link list object, link it into the top of the list.

`
virtual void addToEnd(linkListObj* newObj);
`  
Given a pointer to a link list object, link it into the end (bottom) of the list.


    virtual void				unlinkTop(void);						// Push off the first one.
    virtual void         	unlinkObj(linkListObj* oldObj);	// Find it and push it off.
    virtual	void		 		dumpList(void);						// Call delete on everyone.
    virtual bool				isEmpty(void);
    virtual linkListObj*	getFirst(void);
    virtual linkListObj*	getLast(void);
    virtual linkListObj*	findMax(linkListObj* present);
    virtual linkListObj*	findMin(linkListObj* present);
    virtual	void				sort(bool decending);
    
    		int			 		getCount(void);
    		linkListObj* 		getByIndex(int index);		