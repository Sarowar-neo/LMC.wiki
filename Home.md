Welcome to the LMC!

Subtraction:
LOOP    LDA B
        BRZ END
        SUB B
        BRA -10 LOOP END
        SUB A
        OUT
        BRZ END
        LDA B
        LDA A
        SUB B
        STA A
        BRA LOOP
END     HLT
A       DAT 10
B       DAT 1
***


![](https://scontent-sit4-1.xx.fbcdn.net/v/t1.0-9/14991902_363528167316489_4019272051850337654_n.jpg?oh=16c587e17c9f0348a1f9187987e80623&oe=588E2CC3)

