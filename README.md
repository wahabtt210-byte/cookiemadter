# cookiemadter
exampole code for sob 25

(struct pet (name species age) #:mutable #:transparent )

(define mypet1 (pet "puppy" "bulldog" 7) )
(define mypet2 (pet "ginger" "labrador" 2) )
(define mypet3 (pet "mikey" "doberman" 5) )

(pet-name mypet1)
(pet-species mypet3)
(pet-age mypet2)

(set-pet-name! mypet1 "barky")
(pet-name mypet1)

(define petlist
           (list
               (pet "puppy" "bulldog" 7) 
               (pet "ginger" "labrador" 2) 
               (pet "mikey" "doberman" 5) 
           )
)           
(define (older-then-4? p)
       (> (pet-age p) 4 )
) 
(older-then-4? mypet2)
(define (pets-older-then-4 1s)
        (filter older-then-4? 1s) )


 (pets-older-then-4 petlist)       


(define all-pets (list mypet1 mypet2 mypet3))



(filter (lambda (pet)
          (> (pet-age pet) 4)) all-pets)



(define car ( 1 2 3)
