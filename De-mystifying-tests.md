May 20 2019

TDD 
One thing that always puzzled me was this idea of Test Driven Development(TDD). If you're like me you have heard of this amazing thing called TDD but no one ever really tells you how to start. So lets try to de-mystify the idea of TDD.

Lets assume you have this function:

function sum(a,b) {
return a + b;
}

Now what should we do with this function lets say a = 5 and b = 'fish' so our sum is going to be 5fish... Well that's no good so we need to design tests to make sure that the value b is going to be an integer.
Enter TDD, now we are going to write a test to handle the case where b is fish. This is represented by this test:
describe ('Sum', () => {
    it('It does not take strings.', () => {
        a = 1;
        b = 'a string';
        expect (sum(a,b)).toBeNull;
}
What the last line is saying that if b is a string it will return null meaning that sum(5, 'fish') should fail.