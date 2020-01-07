Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eu mi commodo, viverra libero nec, feugiat turpis. Mauris sit amet arcu vestibulum, lobortis ipsum id, feugiat lorem. Donec est justo, sagittis ac libero nec, imperdiet rhoncus lacus. Proin scelerisque ligula nec ullamcorper elementum. Aliquam efficitur mi eu lacinia efficitur. Duis blandit dignissim eleifend. In hac habitasse platea dictumst.

Vestibulum ut varius lorem. Nullam eleifend tristique dictum. Praesent efficitur ligula ut nisl rutrum finibus. Fusce quis tellus non lorem fringilla rhoncus. Etiam mollis mi in libero mollis pretium. Phasellus porttitor nulla diam, sed molestie tellus sodales a. Donec est purus, porta eu ligula eu, molestie facilisis sapien.

Maecenas pretium dapibus sem et dictum. Suspendisse dictum, enim ut fermentum lacinia, ipsum risus sodales ipsum, eu lacinia lectus augue id quam. Donec dictum finibus justo sed sollicitudin. Nullam fermentum interdum metus. Ut malesuada nisl ante, a facilisis mauris viverra ut. Aliquam erat volutpat. Vestibulum ultricies luctus ipsum, vitae tincidunt neque feugiat ut.

Nullam tempor dapibus tellus, pellentesque facilisis felis. Vestibulum sed pretium sapien, id porta dolor. Maecenas quis luctus nisl. Etiam commodo tempus lacus, sed hendrerit est. Duis nec ornare nulla, id rhoncus quam. Donec id egestas tortor. Quisque molestie felis auctor tristique suscipit. Nulla facilisi. Nulla ornare fringilla dui, id consectetur felis bibendum facilisis. Cras fermentum nec elit quis fermentum. Quisque aliquet dapibus facilisis. Maecenas at feugiat purus. Maecenas dictum, lorem eu faucibus maximus, diam purus tincidunt nisl, quis sollicitudin dui augue non orci. Pellentesque et metus vel leo convallis porta at in tellus. Fusce ut odio vel velit pretium blandit.

Integer neque velit, gravida a molestie sed, euismod ultrices diam. Donec eget mi quis lectus elementum vulputate vitae id felis. Cras non urna magna. Sed ac mi vel erat maximus vestibulum ut at justo. In rhoncus sem accumsan mi fringilla suscipit. Sed at felis at odio rhoncus posuere. Ut quis interdum turpis. Nulla facilisi. Nulla elementum, nisl ut porta varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.


Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eu mi commodo, viverra libero nec, feugiat turpis. Mauris sit amet arcu vestibulum, lobortis ipsum id, feugiat lorem. Donec est justo, sagittis ac libero nec, imperdiet rhoncus lacus. Proin scelerisque ligula nec ullamcorper elementum. Aliquam efficitur mi eu lacinia efficitur. Duis blandit dignissim eleifend. In hac habitasse platea dictumst.

Vestibulum ut varius lorem. Nullam eleifend tristique dictum. Praesent efficitur ligula ut nisl rutrum finibus. Fusce quis tellus non lorem fringilla rhoncus. Etiam mollis mi in libero mollis pretium. Phasellus porttitor nulla diam, sed molestie tellus sodales a. Donec est purus, porta eu ligula eu, molestie facilisis sapien.

Maecenas pretium dapibus sem et dictum. Suspendisse dictum, enim ut fermentum lacinia, ipsum risus sodales ipsum, eu lacinia lectus augue id quam. Donec dictum finibus justo sed sollicitudin. Nullam fermentum interdum metus. Ut malesuada nisl ante, a facilisis mauris viverra ut. Aliquam erat volutpat. Vestibulum ultricies luctus ipsum, vitae tincidunt neque feugiat ut.

Nullam tempor dapibus tellus, pellentesque facilisis felis. Vestibulum sed pretium sapien, id porta dolor. Maecenas quis luctus nisl. Etiam commodo tempus lacus, sed hendrerit est. Duis nec ornare nulla, id rhoncus quam. Donec id egestas tortor. Quisque molestie felis auctor tristique suscipit. Nulla facilisi. Nulla ornare fringilla dui, id consectetur felis bibendum facilisis. Cras fermentum nec elit quis fermentum. Quisque aliquet dapibus facilisis. Maecenas at feugiat purus. Maecenas dictum, lorem eu faucibus maximus, diam purus tincidunt nisl, quis sollicitudin dui augue non orci. Pellentesque et metus vel leo convallis porta at in tellus. Fusce ut odio vel velit pretium blandit.



//test



//Template literals

let firstName = 'Tim';
let lastName = 'Jones';

console.log(firstName + ' '+lastName);

console.log(`My name is ${firstName} ${lastName}`);

//New String methods

let message ='Hello World ';
console.log(message.startsWith('World',6));

console.log(message.endsWith('Hello',5));

console.log(message.repeat(2));

let fullName =getName`My name is ${firstName} ${lastName}`;


function getName(fullName,...args){
   
    let updatedText= fullName.map( (item,index) => {        
        return `${item}${args[index] || ""} `;
    });
    console.log(updatedText.join(""));

}










Integer neque velit, gravida a molestie sed, euismod ultrices diam. Donec eget mi quis lectus elementum vulputate vitae id felis. Cras non urna magna. Sed ac mi vel erat maximus vestibulum ut at justo. In rhoncus sem accumsan mi fringilla suscipit. Sed at felis at odio rhoncus posuere. Ut quis interdum turpis. Nulla facilisi. Nulla elementum, nisl ut porta varius, leo nisl aliquam leo, sit amet viverra ligula odio eget nulla. Aenean eu ante in arcu lobortis scelerisque. Aliquam neque libero, tempor non nibh quis, dapibus cursus nunc. Etiam eleifend varius felis eu mattis.