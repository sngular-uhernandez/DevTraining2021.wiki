Program the accum function, which has the behavior of the following examples, that complies with the test cases defined in the AccumClsTest class.

### Examples:

* accum("abcd")    -> A-Bb-Ccc-Dddd
* accum("RqaEzty") -> R-Qq-Aaa-Eeee-Zzzzz-Tttttt-Yyyyyyy
* accum("cwAt")    -> C-Ww-Aaa-Tttt

### Use the next Class

> public class AccumCls {
> public static String accum(String str) {
> //Code
> }
> }

### Use this Unit Testing:

`public class AccumClsTest {
    @Test`
    `public void test() {`
        `assertEquals("Z-Pp-Ggg-Llll-Nnnnn-Rrrrrr-Xxxxxxx-Qqqqqqqq-Eeeeeeeee-Nnnnnnnnnn-Uuuuuuuuuuu",AccumCls.accum("ZpglnRxqenU"));`
        `assertEquals("N-Yy-Fff-Ffff-Sssss-Gggggg-Eeeeeee-Yyyyyyyy-Yyyyyyyyy-Llllllllll-Bbbbbbbbbbb",AccumCls.accum("NyffsGeyylB"));`
        `assertEquals("M-Jj-Ttt-Kkkk-Uuuuu-Bbbbbb-Ooooooo-Vvvvvvvv-Qqqqqqqqq-Rrrrrrrrrr-Uuuuuuuuuuu",AccumCls.accum("MjtkuBovqrU")); `
        `assertEquals("E-Vv-Iii-Dddd-Jjjjj-Uuuuuu-Nnnnnnn-Oooooooo-Kkkkkkkkk-Mmmmmmmmmm-Mmmmmmmmmmm",AccumCls.accum("EvidjUnokmM")); `
        `assertEquals( "H-Bb-Iii-Dddd-Eeeee-Vvvvvv-Bbbbbbb-Xxxxxxxx-Nnnnnnnnn-Cccccccccc-Ccccccccccc",AccumCls.accum("HbideVbxncC"));    `
    `}`
`}`