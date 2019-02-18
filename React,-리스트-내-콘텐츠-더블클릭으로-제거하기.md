    import React, {Component} from 'react';
    
    class IterationSample extends Component{
      constructor(props){
        super(props)
        this.state = {
          names : ["눈사람", "얼음", "눈", "바람"],
          name: ''
        }
      }
      handleChange = (e)=>{
        this.setState({
          name: e.target.value
        });
      }
      handleInsert = (e)=>{
        this.setState({
          names : this.state.names.concat(this.state.name),
          name : ''
        });
      }
      //더블 클릭 시 해당 내용 제거
      handleRemove = (index)=>{
        //편의상 name의 레퍼런스를 미리 만듦
        const {names} = this.state;
    
        this.setState({
          names: [
            ...names.slice(0, index),
            ...names.slice(index+1, names.length)
          ]
        });
      }
      render(){
        const nameList = this.state.names.map(
          (name, index)=>(<li key={index} onDoubleClick={()=>this.handleRemove(index)}>{name}</li>)
        );
        //key 값이 존재한다면 이 값을 사용하여 어떤 변화가 일어났는지 더욱 빠르게 알아낼 수 있습니다.
        // key 값은 언제나 유일해야 합니다.
        // 따라서 데이터가 가진 고윳값을 key값으로 설정해야 합니다
        return(
          <div>
            <input 
              type="text"
              onChange={this.handleChange}
              value={this.state.name}
            />
            <button onClick={this.handleInsert}>추가</button>
            <ul>
              {nameList}
            </ul>
          </div>
        )
      }
    }
    
    export default IterationSample;