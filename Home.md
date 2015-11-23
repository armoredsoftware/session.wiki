Welcome to the session wiki!

## Notes - 22 November 2015 - 9:33 PM

Looking through the first two attempts at defining session types:

* [ ] I don't understand the benefit of having every operation its own type with no constructors.  The result is a collection of types with no witnesses.  If you want every operation to be it's own type, use `Inductive` with a single constructor.  Still, I don't get the benefit unless you're trying to create a fixed point of the various types together.
* [ ] `Dual` looks good and defines when two operation types correspond to each other.  You can specify two protocol signatures and determine if each of their operations has corresponding dual in the other protocol.
* [ ] Is `Dual` checked by the type checker or by execution?  I think the latter.  Is this the way it should be?
* [ ] What does execution look like?
* [ ] Think about threading an evidence bundle through protocol execution.  Specifically, you're sending and receiving things of some type.  What is that type?  How might we prove or disprove that a resulting value is of that type?  How does the type change from one send/receive pair to the next?  I want to know from the typechecker that a resulting bundle is or is not well-formed.  Then I want to instantiate that bundle with specific values.
* [ ] The values created by the constructed types are not themselves  types.  Specifically, `(A :!: R)` is not a type, but a value of type `ProtoA`.  Can we make it a type?  Can I say that a particular protocol is of this type?  Let's leave things as they are and let `(a :!: r)` be sending an `a` of some type `A` to a corresponding receiver and then engaging in `r`.  This is of type `ProtoA`.  I want it to be of some type `A!R` where `!` is a type operation. Specifically:

		(a :!: r):A!R

	where `A` is the type of the message and `R` is the assembled type  of the following message sequence.  If we do this, the type checker can now help determine if a specific message sequence is of the right type.

## Notes - 22 November 2015 - 10:55 PM

* Your last point above is what bothered me the most about my initial encoding.  The operators :!: and :?: constructed values, not types.  I think it may be worth trying an encoding similar to Chlipala's certified type checker (copied here for convenience) : 
  

6.5 A Type-Checking Example
We can apply these specification types to build a certified type checker for a simple expression
language.

Inductive exp : Set :=
| Nat : nat → exp
| Plus : exp → exp → exp
| Bool : bool → exp
| And : exp → exp → exp.

Inductive type : Set := TNat | TBool.

Inductive hasType : exp → type → Prop :=
| HtNat : ∀ n,
hasType (Nat n) TNat
| HtPlus : ∀ e1 e2,
hasType e1 TNat
→ hasType e2 TNat
→ hasType (Plus e1 e2 ) TNat
...



This creates a "type-language" and "value language", then links them with a HasType relation.  In my next attempt, I'll try to mimic this for protocols.

I think it's interesting that traditional values (Nat, Bool) are mixed with operations(Plus, And) in the expression language.  I can imagine a similar implementation for protocols, with values like Nonces and Signatures mixed with operations like send, receive, bundle, etc.  

## Notes - 23 November 2015 - 9:11 AM

I wrote the following before I read the above.  Need to pull before I write...  Regardless, I think we are generally on the same page.

It just struck me what you're trying to do with making the individual session actions separate types.  I think you're trying to do exactly what I thought you should do - make `ProtoA` capture more than it currently does.  If that's the case, then in the type `A!R` the `!` operator is a type operator.  Something like this:

    Notation "x!y" := (send A R)

where `A` and `R` are types instead of constructors for `ProtoA`.  If that's the case, then something like:

    nat ! Session

would be the type of 

    3 :!: Eps

where `3:nat` and `Eps:Session`.  (Ignore the specifics of naming - we can clean that up.)

If we can prove something like:

    forall s: nat!Session, (p s)

then we know something about all protocols of type `s` and can instantiate `s` for a specific protocol.  That should give us something close to what we did in class for `{n=m}+{n<>m}` and `{1=1}+{1<>1}`.

For once, the Haskell might be leading us astray...

=======