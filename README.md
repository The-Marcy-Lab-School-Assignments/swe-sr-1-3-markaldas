# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

## Response

### findIndex
`findIndex()` is used when you want to find the index of a element in a array that meets a specific custom condition that you place and it will return the index of the first element in a array that satisfies that condition. While `indexOf()` searches for the index of a element in a array that meets a specific value, and it will return the index of the first element that meets this specific value. I would use `findIndex()` when trying to irritate in a array to find a specific custom condition like when a number is less than 13. I would use `indexOf()` when searching for a specific value in a array, like a string `'Mark'` or a number 13.

`findIndex()` example:

```js
const arr = [11, 23, 3, 13, 22];
const findArray = arr.findIndex((element) => element < 10);

console.log(findArray) // will give me 2 because it will return the index of the specific condition that I placed in findIndex()
```

`indexOf()` example:

```js
const arr = [11,23,3,13,22];
const indexOfArray = arr.indexOf(13);

console.log(indexOfArray) // this will give you 3 because that is the index of the specific value that I placed in indexOf();
```
